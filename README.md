<div align="center">

# 🛸 Space Rover: Gesture-Controlled Rover Game

**Raise your hand, steer a real rover. This IBM-sponsored software engineering capstone at Ontario Tech University combines hand-gesture recognition, cloud-native Java microservices, live scoring and full observability.**

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Open Liberty](https://img.shields.io/badge/Open_Liberty-5E9C2E)
![MicroProfile](https://img.shields.io/badge/MicroProfile_5.0-E46B2A)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)

<table>
<tr>
<td><img src="services/client/images/home.png" alt="Space Rover home screen" width="420"></td>
<td><img src="services/client/images/game.png" alt="In-game view with health, timer and score" width="420"></td>
</tr>
</table>

</div>

---

## What it is

A player stands in front of a webcam and steers a physical rover around a mission board with **hand gestures**. The rover collects resources from each planet before the clock runs out. Scores stream live to a web client and are saved to a leaderboard, and every service is monitored with Prometheus and Grafana.

The project builds on **IBM's open-source [Open Liberty Space Rover Mission](https://github.com/OpenLiberty/space-rover-mission)** (EPL-2.0). As an IBM-sponsored capstone (supervised by Dr. Akramul Azim), our team got the full system running end to end: we integrated Open Liberty on a **Raspberry Pi**, wired up hand-detection control and ran it as a game.

## How it works

```mermaid
flowchart LR
    CAM["📷 Webcam"] --> G["Gesture control<br/>OpenCV + MediaPipe<br/>(VGG19 CNN explored)"]
    G -- "WebSocket<br/>F / B / L / R / S" --> GS["Game Service<br/>Open Liberty · MicroProfile"]
    GS <--> R["🛸 Rover<br/>+ mission board"]
    GS -- "WebSocket<br/>health · score · time" --> C["React client<br/>TypeScript · Tailwind"]
    GS -- REST --> LB["Leaderboard Service<br/>Open Liberty"] --> DB[("MongoDB")]
    GS & LB -. metrics .-> P["Prometheus"] --> GF["Grafana"]
```

| Component | What it does |
|---|---|
| **Gesture control** (`gestures/`) | Hand tracking turns webcam frames into movement commands and streams them over WebSockets. Includes a VGG19 transfer-learning notebook for gesture classification. |
| **Game service** (`services/game`) | Java on Open Liberty (Jakarta EE 9.1 + MicroProfile 5.0: WebSockets, Health, Config, Metrics, Fault Tolerance). The hub that connects gestures, rover, board and client. |
| **Leaderboard** (`services/leaderboard`) | REST API on Open Liberty backed by MongoDB. |
| **Client** (`services/client`) | React + TypeScript + Tailwind: signup, live game view and leaderboard. |
| **Monitoring** (`services/prometheus`, `services/grafana`) | Prometheus scrapes MicroProfile Metrics, and Grafana dashboards show it live. |
| **Mocks** (`services/mock`) | Keyboard-controlled rover and board to run the full game loop without hardware. |

## Run it

```bash
./start_demo.sh   # Docker Compose stack + gesture control loop
```

You need Docker, docker-compose and Python 3. The client runs at `localhost:3000` and Grafana at `localhost:3010`. See [`services/mock`](services/mock/README.md) to play without the physical rover.

<details>
<summary>🖼️ More screens</summary>

<img src="services/client/images/signup.png" alt="Signup" width="420"> <img src="services/client/images/leaderboard.png" alt="Leaderboard" width="420">
<img src="services/client/images/finish.png" alt="Mission complete" width="420">
</details>

## Credits & license

Original Space Rover Mission © 2022 IBM Corporation and others, licensed under the [Eclipse Public License 2.0](LICENSE). Source files keep their original IBM copyright headers. This repo is our capstone build of that project.

---

**Yousif Sarmad** · [LinkedIn](https://www.linkedin.com/in/yousif-sarmad-16794692) · [GitHub](https://github.com/YousifSarmad)
