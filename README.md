# NavGO: Real-Time Campus Fleet Management System

> **A high-concurrency, low-latency fleet management system that tracks 25+ buses in real-time using WebSockets.**

---

## Introduction

**NavGO** is a real-time transit tracking solution designed to eliminate the uncertainty of waiting for college buses. It bridges the gap between **Drivers** (Android App) and **Students** (Web Dashboard) by establishing a live, bidirectional data stream.

Unlike traditional tracking apps that use HTTP polling (asking "Where are you?" every few seconds), NavGO uses **WebSockets** to keep a persistent connection open, ensuring that bus locations are updated on student maps within **milliseconds**.

---

##  How It Works (The Core Logic)

The system is built on a **Pub/Sub (Publish-Subscribe)** architecture. It treats location data as a stream of events rather than static database entries.

### 1. The Driver (The Publisher) 📱

The Driver uses an Android application that acts as a beacon.

* **GPS Capture:** Every 3 seconds, the app captures the bus's coordinates (Latitude, Longitude, Speed).
* **The Payload:** It wraps this data into a lightweight JSON packet.
* **The Push:** Instead of opening a new connection for every update, it sends this packet through an **always-open WebSocket tunnel** to the server.

### 2. The Server (The Traffic Controller) 🖥️

The Spring Boot backend acts as a high-speed switchboard.

* **State Management:** It uses an **In-Memory Data Store** (`ConcurrentHashMap`) to hold the latest location of every bus. We do not write every single movement to the database (PostgreSQL) to avoid disk I/O bottlenecks.
* **Broadcasting:** As soon as a location arrives, the server instantly identifies which students are "subscribed" to that specific bus and forwards the packet to them.

### 3. The Student (The Subscriber) 🎓

The Student uses a Web Dashboard (Next.js/HTML).

* **Live Rendering:** The browser receives the JSON packet and updates the marker on the map seamlessly without a page refresh.

---

## System Architecture

### Tech Stack

| Component | Technology | Reason for Choice |
| --- | --- | --- |
| **Backend** | Java 17, Spring Boot 3 | Robust concurrency and thread pooling. |
| **Protocol** | Native WebSockets | Low overhead and full-duplex communication. |
| **Data Store (Live)** | ConcurrentHashMap (RAM) | O(1) read/write speed for real-time latency. |
| **Data Store (Static)** | PostgreSQL | Reliable storage for Routes, Stops, and Users. |
| **Deployment** | Docker | Containerization for consistent environments. |

---

Here is the updated **Connection Handshake** and **Data Flow** section, reflecting the cleaner **Message-Driven** architecture where the URL is generic and the "Role" is defined by the JSON payload.

---

##  The Detailed Data Flow

### 1. Connection Handshake (Generic)

Unlike traditional architectures that hardcode roles in the URL, NavGO uses a single, unified entry point.

* **Driver** connects to: `ws://api.navgo.com/ws/track`
* **Student** connects to: `ws://api.navgo.com/ws/track`
* **Server Action:** The server "Upgrades" the HTTP request to a persistent WebSocket connection. At this specific moment, the server views both connections as "Anonymous" and open.

### 2. Role Definition (The First Payload)

The "Role" is established instantly by the **first message** the client sends.

* **Student Action:** The frontend immediately sends a **Subscribe** payload.
```json
{ "type": "SUBSCRIBE", "busId": "101" }

```


* *Server Logic:* "Ah, this session wants data for Bus 101. I will add them to the '101-Subscribers' list."


* **Driver Action:** The Android app sends its first **Location** payload.
```json
{ "type": "LOCATION_UPDATE", "busId": "101", "lat": 22.7, "lon": 75.8 }

```

* *Server Logic:* "Ah, this session IS Bus 101. I will update the map and notify the subscribers."



### 3. Real-Time Event Loop

Once the intent is established, the loop begins:

1. **Trigger:** The Bus moves. The Driver app sends another `LOCATION_UPDATE` JSON.
2. **Process:** The Server receives the JSON, updates its RAM (ConcurrentHashMap), and looks up the list of subscribers for "101".
3. **Broadcast:** The Server loops through that list and pushes the JSON packet to every connected Student.
4. **Render:** The Student's browser receives the packet and moves the bus icon on the map.

**Latency:** This entire cycle happens in **< 200ms**.

## Challenges & Solutions

| Challenge | Solution |
| --- | --- |
| **Database Lag** | Writing GPS to Disk is slow. I moved live state to **RAM (In-Memory)** and only used DB for static data. |
| **Concurrency** | Multiple buses updating map simultaneously causes crashes. I used **`ConcurrentHashMap`** for thread-safe non-blocking operations. |
| **Network Dropouts** | Mobile networks are flaky. I implemented **Heartbeat (Ping/Pong)** logic to detect and handle "Zombie" connections. |

---

##  Future Improvements

* **Redis Integration:** To scale beyond a single server instance.
* **Trip History:** Asynchronously flushing RAM data to a Time-Series DB for analytics.
* **ETA Calculation:** Integrating Google Directions API to predict arrival times.

---

### 👤 Author

**Akash Bais**

* Java Backend Developer
* [LinkedIn](https://linkedin.com/in/bais-akash) | [Email](mailto:akashbais41203@gmail.com)
