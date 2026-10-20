# 👋 Hi, I'm Raja Sekhar Avatala (@A-Raja)

**Software Engineer at TCS** | Full-Stack & Cloud Systems | Real-Time Distributed Architectures  
📍 India &nbsp;|&nbsp; ✉️ [avatalarajasekhar@gmail.com](mailto:avatalarajasekhar@gmail.com) &nbsp;|&nbsp; 📱 +91 8886189710

---

### 🚀 Featured Production Engineering Projects

#### 1. [IndiaChat — High-Concurrency Real-Time Community & Social Platform](http://152.70.74.91/)
> **[👉 Click Here to Launch Live Application](http://152.70.74.91/)** &nbsp;*(Deployed & Live on Oracle Cloud Linux)*

A scalable, low-latency, real-time messaging and community platform built from scratch with custom bidirectional WebSocket protocols, fraud-prevention hardware fingerprinting, and zero external database latency overhead.

* **Key Engineering Highlights & Architectural Solutions**:
  * **Real-Time Bidirectional Event Streaming**: Low-latency Socket.IO engine managing multi-room broadcasting, active presence tracking, individual private conversations, and typing indicators.
  * **Anti-Fraud & Anti-Clone Security (Hardware Fingerprinting)**: Designed a client-side **Canvas 2D subpixel renderer + WebGL unmasked GPU** fingerprinting engine that detects and blocks unauthorized multi-account creation across Incognito/Private tabs on the same machine.
  * **Traffic Shaping & DDoS/Spam Protection**: Implemented a **Token-Bucket burst limiter** (3-burst allowance with continuous refill) and millisecond message spacing to prevent chat flooding.
  * **Ephemeral Storage Management**: Developed an automated 5-minute file self-destruction sweeper for photos, voice notes, and videos, keeping cloud server disk usage permanently lean.
  * **Zero-Asset Audio Synthesizer**: Client-side Web Audio API audio frequency ramp generator for notification pings without external sound asset network requests.
  * **Cloud Infrastructure**: Deployed on an **Oracle Cloud Infrastructure (OCI) ARM64 Linux VM**, reverse-proxied with **Nginx**, and supervised via **PM2** with systemd auto-restart.

* **Tech Stack**:
  `Node.js` &bull; `Express` &bull; `Socket.IO` &bull; `JavaScript (ES6+)` &bull; `WebGL & Canvas APIs` &bull; `Web Audio API` &bull; `Tailwind CSS` &bull; `Nginx` &bull; `PM2` &bull; `Oracle Cloud (OCI)`

---

#### 2. [Quantitative Stock Analytics & Trading Platform](https://stocks.ramethi.com/)
> **[👉 Click Here to Launch Stock Platform](https://stocks.ramethi.com/)** &nbsp;*(Live on production domain with SSL)*

An algorithmic stock market analytics platform designed for real-time market data evaluation, quantitative financial modeling, and high-throughput time-series visualization.

* **Key Engineering Highlights**:
  * Financial data aggregation pipeline and algorithmic screening.
  * Low-latency API response times with secure authentication and session management.
  * Monitored and hosted on Oracle Cloud Linux with production Nginx reverse proxy routing.

* **Tech Stack**:
  `Python` &bull; `FastAPI / Uvicorn` &bull; `Time-Series Analytics` &bull; `Nginx Reverse Proxy` &bull; `Linux (Ubuntu)`

---

### 🛠️ Technical Skills & Core Competencies

* **Languages**: JavaScript (ES6+), Python, HTML5, CSS3, SQL
* **Backend & Real-Time**: Node.js, Express, Socket.IO, WebSockets, FastAPI, RESTful APIs
* **Cloud & DevOps**: Oracle Cloud Infrastructure (OCI), Nginx Reverse Proxy, Linux (Ubuntu ARM64), PM2 Process Management, Git / GitHub
* **System Design & Security**: Anti-Bot Hardware Fingerprinting (Canvas/WebGL), Token-Bucket Rate Limiting, Ephemeral Storage Lifecycle, Traffic Throttling

---

### 📬 Contact & Connect
* **Email**: [avatalarajasekhar@gmail.com](mailto:avatalarajasekhar@gmail.com)
* **Phone**: +91 8886189710
* **GitHub**: [github.com/A-Raja](https://github.com/A-Raja)
