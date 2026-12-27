# architecture diagram
flowchart TD
    U["Client / curl"] -->|"POST /jobs, GET /jobs/{id}"| API["API Service<br/>(FastAPI)"]
    D["Dashboard Page<br/>(queued, running, done, failed, dead)"] -->|"GET /stats, /jobs"| API
    API <-->|"Enqueue, status, lease metadata"| R["VM A: vm-redis<br/>(Private IP: 172.16.0.4 | AOF + Auth)"]
    R -->|"Claim, heartbeat, ACK"| B["VM B: systemd<br/>Worker 1 & Worker 2"]
    R -->|"Claim, heartbeat, ACK"| C["VM C: systemd<br/>Worker 3"]
    B -->|"Thumbnails + reports"| S[("Results Storage / DB")]
    C -->|"Thumbnails + reports"| S
