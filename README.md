# 🚨 Student-SOS

A real-time campus emergency request system that lets students broadcast an SOS when they urgently need an essential item during exams, practicals, or class sessions.

---

# ✨ Features

- 📡 Real-time SOS broadcasting using WebSocket (STOMP over SockJS)
- 📱 Phone-number-based identity with zero password friction
- 🧮 Karma discipline system — every SOS costs 5 karma points
- 🏆 Live leaderboard ranked by remaining karma
- 🗂️ SOS history persisted in MySQL
- 👥 Student directory with karma standings
- 🔒 Optimistic locking with `@Version` for concurrent karma updates

---

# 🏗️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Java 17, Spring Boot 4.0.3 |
| Database | MySQL, Spring Data JPA, Hibernate |
| Real-time | Spring WebSocket, STOMP, SockJS |
| Concurrency | JPA optimistic locking (`@Version`) |
| Build | Maven |
| Frontend | HTML, CSS, JavaScript (not included in this repository — see Known Limitations) |

---

# 🧭 System Architecture

```mermaid
flowchart LR
    subgraph Client["Student browser"]
        UI["HTML + JavaScript UI"]
        SOCK["STOMP client over SockJS"]
    end

    subgraph API["Spring Boot 4 · :8080"]
        SC["StudentController<br/>/students/**"]
        SOC["SosController<br/>/sos/**"]
        SS["StudentService"]
        SOS["SosService<br/>karma gate + deduction"]
        NS["NotificationService<br/>SimpMessagingTemplate"]
        WS["WebSocketConfig<br/>@EnableWebSocketMessageBroker"]
        SR["StudentRepository"]
        SOR["SosRepository"]
    end

    DB[("MySQL 8<br/>students · sos_requests")]

    UI -->|"HTTP / JSON"| SC
    UI -->|"POST /sos/{phone}"| SOC
    SC --> SS --> SR --> DB
    SOC --> SOS
    SOS --> SR
    SOS --> SOR --> DB
    SOS -->|"broadcastSOS()"| NS
    NS -->|"convertAndSend /topic/sos"| WS
    WS -.->|"/ws · SockJS fallback"| SOCK
    SOCK -.->|"fan-out to every subscriber"| UI
```

**Layers**

| Layer | Classes | Responsibility |
|---|---|---|
| Web | `StudentController`, `SosController` | HTTP endpoints, request binding |
| Service | `StudentService`, `SosService`, `NotificationService` | Karma rules, persistence, broadcast |
| Repository | `StudentRepository`, `SosRepository` | Spring Data JPA access |
| Domain | `Student`, `SosRequest` | Entities mapped to MySQL tables |
| Transport | `WebSocketConfig` | STOMP broker and SockJS endpoint |

---

# 🚀 Quick Start

## Prerequisites

- JDK 17+
- MySQL 8+
- Maven 3.6+ (or use the bundled `./mvnw`)

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/Pratikk404/Student-sos.git
cd Student-sos
```

### 2. Create the database

```sql
CREATE DATABASE studentsos;
```

### 3. Configure `src/main/resources/application.properties`

The file in this repository is a placeholder (it contains a note rather than configuration). Replace its contents with:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/studentsos
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
server.port=8080
```

`ddl-auto=update` lets Hibernate create `students` and `sos_requests` on first start. Commit only a template, never real credentials.

### 4. Run the backend

```bash
./mvnw spring-boot:run
```

```text
http://localhost:8080
```

### 5. Try it without a frontend

```bash
# Register a student (karma defaults to 100)
curl -X POST http://localhost:8080/students \
  -H "Content-Type: application/json" \
  -d '{"name":"Pratik","phoneNumber":"9876543210"}'

# Raise an SOS (costs 5 karma, broadcasts on /topic/sos)
curl -X POST "http://localhost:8080/sos/9876543210?item=Calculator&location=Lab%203"

# Leaderboard
curl http://localhost:8080/students/leaderboard
```

### 6. Run the tests

```bash
./mvnw test
```

The repository contains a single `contextLoads` test, so `./mvnw test` needs a reachable MySQL instance with the properties above. It verifies wiring, not behaviour — see Known Limitations.

---

# 📡 API Reference

## Student APIs

| Endpoint | Method | Description |
|---|---|---|
| `/students` | POST | Register new student (JSON body, karma starts at 100) |
| `/students` | GET | Get all students |
| `/students/phone/{phone}` | GET | Get student by phone number |
| `/students/leaderboard` | GET | Get students ranked by karma |

## SOS APIs

| Endpoint | Method | Description |
|---|---|---|
| `/sos/{phoneNumber}?item=&location=` | POST | Trigger SOS, deduct karma, broadcast alert |
| `/sos` | GET | Retrieve all SOS requests |

Example response from `POST /sos/9876543210`:

```json
{
  "id": 1,
  "studentId": 1,
  "studentName": "Pratik",
  "timestamp": "2026-12-04T18:30:12.441"
}
```

---

# 📡 WebSocket / STOMP Communication

The alert channel is one-way: the server broadcasts, clients subscribe. There are no STOMP inbound message handlers in this application.

**Broker configuration** (`WebSocketConfig`):

| Setting | Value | Meaning |
|---|---|---|
| STOMP endpoint | `/ws` | WebSocket handshake URL, with SockJS fallback |
| Simple broker | `/topic` | In-memory broker for subscribed destinations |
| App prefix | `/app` | Reserved for future `@MessageMapping` handlers (unused today) |
| Broadcast destination | `/topic/sos` | Only destination currently published to |

**How a client listens**

```js
const socket = new SockJS('http://localhost:8080/ws');
const client = Stomp.over(socket);

client.connect({}, () => {
  client.subscribe('/topic/sos', (frame) => {
    console.log(frame.body); // plain-text alert
  });
});
```

**Payload** broadcast by `NotificationService`:

```text
SOS ALERT
Student: Pratik
Item Needed: Calculator
Location: Lab 3
```

The payload is plain text, not JSON — a consumer parses lines if it needs structured fields. `SockJS` is enabled so browsers without native WebSocket support still connect; the server keeps the subscription list in memory, so the alert reaches every connected client immediately and is lost if nobody is listening.

---

# 🔁 Concurrent Updates and Optimistic Locking

Karma is the shared, mutable value: every SOS decrements the sender's balance. Two simultaneous SOS requests from the same student would otherwise read the same starting karma and write back the same reduced value, losing one deduction.

`Student` guards against that with a version column:

```java
@Entity
public class Student {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 10)
    private String phoneNumber;

    @Column(nullable = false)
    private Integer karma = 100;

    @Version
    private Long version;
}
```

How it behaves:

1. `SosService` loads the `Student` (version `n`), checks `karma >= 5`, and sets `karma - 5`.
2. Hibernate issues `UPDATE students SET karma = ?, version = n + 1 WHERE id = ? AND version = n`.
3. The first writer succeeds. A second writer holding the stale version matches zero rows, and Hibernate throws `OptimisticLockingFailureException`.
4. The conflicting request fails instead of silently overwriting the other deduction, so no karma is lost.

This is a correctness guard, not a retry policy — the exception is not caught in `SosService`, so a conflict surfaces as a server error rather than an automatic retry. The write is also not wrapped in a transaction: the karma update and the SOS insert are two separate saves, so a failure between them could leave karma deducted with no request row. Wrapping `createSos` in `@Transactional` (and retrying on `OptimisticLockingFailureException`) is the next step.

---

# 🔄 System Logic

```text
Student Registers
      │
      ▼
Initial Karma = 100
      │
      ▼
Student Sends SOS
      │
      ├── If karma < 5
      │       → Request Rejected
      │
      └── If karma ≥ 5
              → Deduct 5 Karma
              → Save SOS Record
              → Broadcast Alert via WebSocket
```

All connected clients receive the SOS notification instantly, and the leaderboard reflects the new karma on its next read.

---

# 📊 Data Models

## Student Entity

| Field | Type | Description |
|---|---|---|
| `id` | Long | Auto-generated primary key |
| `name` | String | Required |
| `phoneNumber` | String | Unique, max 10 characters |
| `karma` | Integer | Defaults to 100 |
| `version` | Long | Optimistic locking field |

## SosRequest Entity

| Field | Type | Description |
|---|---|---|
| `id` | Long | Auto-generated primary key |
| `student` | Student | `@ManyToOne` → `students.id` |
| `timestamp` | LocalDateTime | Set when the request is created |

> `item` and `location` are intentionally not persisted. They travel as request parameters and are only broadcast over WebSocket.

**Relationship:** `students (1) ──< sos_requests (many)`, joined on `student_id`.

---

# 📂 Project Structure

```text
studentsos/
├── src/main/java/com/studentsos/studentsos/
│   ├── config/WebSocketConfig.java
│   ├── controller/ (StudentController, SosController)
│   ├── dto/        (StudentDTO, SosRequestDTO)
│   ├── entity/     (Student, SosRequest)
│   ├── repository/ (StudentRepository, SosRepository)
│   ├── service/    (StudentService, SosService, NotificationService)
│   └── StudentsosApplication.java
├── src/main/resources/application.properties
├── src/test/java/com/studentsos/studentsos/StudentsosApplicationTests.java
├── mvnw
└── pom.xml
```

---

# 🧠 Core Design Concepts

- Karma acts as a natural rate limiter — no admin moderation needed.
- Optimistic locking prevents lost karma updates under concurrency.
- Broadcasting over STOMP keeps the alert path server-push instead of polling.
- Frictionless phone-number identity suits an emergency; it is not authentication.

---

# ⚠️ Known Limitations

Documented rather than hidden, because each one changes how the system can be used:

- **No authentication.** Any caller who knows a phone number can raise an SOS or read data; `CORS` is open to `*` and identity is the phone number in the URL.
- **Frontend not included.** The README previously pointed at an `index.html` that is not in the repository.
- **Single context test.** There are no unit or integration tests for the karma rule, the controller endpoints, or the broadcast.
- **Non-atomic SOS.** Karma deduction and SOS insert are separate saves and are not wrapped in a transaction.
- **Broadcasts are transient.** The in-memory broker does not replay messages to clients that connect after an SOS.
- **`item` and `location` are not stored.** History shows only who raised an SOS and when.

---

# 🔮 Future Scope

- Lender acceptance workflow
- Karma rewards for successful fulfilment
- SOS auto-expiry with Spring `@Scheduled`
- Urgency levels (low / medium / high)
- SMS fallback notifications
- Android / iOS client
- Transactional SOS creation with retry on optimistic-lock conflicts

---

# 👥 Team

Built as a Semester IV Mini Project
Department of Computer Engineering
University of Mumbai
