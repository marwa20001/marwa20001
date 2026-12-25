# Hi, I'm Marwa Al-Sheyyab

Computer and network engineer working in data analytics and machine learning, based in Irbid, Jordan.
I build machine-learning systems that end in a **decision** (whom to target, when to alert, what to block), and measure them on public data.

## Projects

### Machine learning and prediction

| Project | What it does | Highlights |
|---|---|---|
| [decision-aware-uplift](https://github.com/marwa20001/decision-aware-uplift) | Uplift models with a decision audit | S/T/X-learners, Qini vs profit, regret of metric-based model choice, explanation stability |
| [churn-risk-api](https://github.com/marwa20001/churn-risk-api) | Churn prediction served as a REST API | Isotonic calibration, cost-based retention threshold, per-customer reasons, FastAPI, Docker |
| [network-intrusion-detection](https://github.com/marwa20001/network-intrusion-detection) | ML intrusion detection on NSL-KDD | Official test split, detection of 17 attack types unseen in training |
| [demand-forecasting-lab](https://github.com/marwa20001/demand-forecasting-lab) | Forecasting benchmark framework | Rolling-origin backtests, MASE, baselines vs Holt-Winters vs ML, interval coverage |

### Networking and security

| Project | What it does | Highlights |
|---|---|---|
| [flowscope](https://github.com/marwa20001/flowscope) | pcap analyser in pure Python | Byte-level header decoding, flow table, port-scan / sweep / SYN-flood detection |
| [auth-log-sentinel](https://github.com/marwa20001/auth-log-sentinel) | SSH attack detection from auth logs | Brute force, spraying, botnet and compromise rules; HTML/JSON reports; run on real LogHub logs |
| [subnet-planner](https://github.com/marwa20001/subnet-planner) | VLSM planner and Cisco IOS generator | /31 links, route summarisation, DHCP and OSPF configuration |

### Business intelligence and analytics

| Project | What it does | Highlights |
|---|---|---|
| [music-store-bi-warehouse](https://github.com/marwa20001/music-store-bi-warehouse) | Star-schema warehouse and KPI analytics | Reconciled ETL, window-function SQL, cohort retention, RFM segments |
| [ab-test-toolkit](https://github.com/marwa20001/ab-test-toolkit) | Experiment analysis | Sample size, sequential testing that survives peeking, Bayesian summaries, simulation checks |
| [data-quality-monitor](https://github.com/marwa20001/data-quality-monitor) | Data validation before dashboards | Schema and range rules, PSI / KS drift, pipeline exit codes |

### Computer engineering

| Project | What it does | Highlights |
|---|---|---|
| [rv32i-emulator](https://github.com/marwa20001/rv32i-emulator) | RISC-V RV32I simulator and assembler | All 37 base instructions, two-pass assembler, recursion and system calls |
| [cache-simulator](https://github.com/marwa20001/cache-simulator) | Trace-driven CPU cache model | Associativity, LRU/FIFO/random, write policies, loop order and tiling, AMAT |
| [cpu-scheduler-sim](https://github.com/marwa20001/cpu-scheduler-sim) | OS scheduling simulator | FCFS to MLFQ, aging, context-switch cost, Gantt charts |

### More networking and IoT

| Project | What it does | Highlights |
|---|---|---|
| [routing-protocol-sim](https://github.com/marwa20001/routing-protocol-sim) | Link-state and distance-vector routing | OSPF-style flooding, count to infinity, split horizon limits |
| [reliable-udp](https://github.com/marwa20001/reliable-udp) | Reliable transfer over UDP | Stop-and-Wait, Go-Back-N, Selective Repeat under loss and reordering |
| [mini-mqtt-broker](https://github.com/marwa20001/mini-mqtt-broker) | MQTT 3.1.1 broker and IoT gateway | asyncio, wildcards, retained and last-will messages, Paho interoperability |
| [imu-sensor-fusion](https://github.com/marwa20001/imu-sensor-fusion) | Sensor fusion for devices | Complementary and Kalman filters, GPS outage, C fixed-point code |

### Full systems

| Project | What it does | Highlights |
|---|---|---|
| [iot-anomaly-pipeline](https://github.com/marwa20001/iot-anomaly-pipeline) | Sensor ingestion to alerts | Data cleaning, SQLite store, streaming detectors, evaluation on the Numenta Anomaly Benchmark |
| [doc-qa-assistant](https://github.com/marwa20001/doc-qa-assistant) | Question answering over documents | BM25 from scratch, cited answers, optional LLM generation, retrieval evaluation |

Earlier work: [heart failure prediction](https://github.com/marwa20001/Machine-Learning-for-Early-Detection-of-Heart-Failure), [house price prediction](https://github.com/marwa20001/house-price-prediction).

Every project in the tables has tests, continuous integration, a licence and a README that explains what it does and where it falls short.

## Skills

- **Languages and data:** Python (pandas, NumPy, scikit-learn, statsmodels, FastAPI), SQL (PostgreSQL, MySQL, SQLite), C++
- **Machine learning and statistics:** classification and calibration, uplift modelling, time-series forecasting, anomaly detection, explainability, A/B testing, Kalman filtering
- **Networking and security:** TCP/IP, subnetting and routing protocols (CCNA training), reliable transport, MQTT, packet and log analysis, intrusion detection, ethical hacking training
- **Computer engineering:** RISC-V assembly, cache and memory hierarchy, OS scheduling, embedded C and fixed-point arithmetic
- **BI and engineering:** Power BI, Tableau, data warehousing and ETL, Git, Docker, GitHub Actions
