# Data: The Heart of Technology

> **Quick pocket guide** for interviews, revision, and system-design discussions.
> Each of the 26 domains contains **10 interview questions with concise answers**.

**Application lens:** Amazon, YouTube, GitHub, Google Maps, Netflix, and wearable technology.

---

## Contents

- [How to Use This Guide](#how-to-use-this-guide)
- [Application Lens](#application-lens)
- [Data Journey Architecture](#data-journey-architecture)
- [1. Devices and Hardware](#1-devices-and-hardware)
- [2. Operating Systems](#2-operating-systems)
- [3. Application Ecosystem](#3-application-ecosystem)
- [4. Frontend Engineering](#4-frontend-engineering)
- [5. Backend Engineering](#5-backend-engineering)
- [6. Databases and Storage](#6-databases-and-storage)
- [7. Infrastructure](#7-infrastructure)
- [8. Cloud Computing](#8-cloud-computing)
- [9. AI and Machine Learning](#9-ai-and-machine-learning)
- [10. Quantum Computing](#10-quantum-computing)
- [11. DevOps and Platform Engineering](#11-devops-and-platform-engineering)
- [12. Cybersecurity and Privacy](#12-cybersecurity-and-privacy)
- [13. Networking and Communication](#13-networking-and-communication)
- [14. Data Engineering](#14-data-engineering)
- [15. Analytics and Business Intelligence](#15-analytics-and-business-intelligence)
- [16. Multimedia and Digital Content](#16-multimedia-and-digital-content)
- [17. Software Testing and Quality](#17-software-testing-and-quality)
- [18. Observability and Monitoring](#18-observability-and-monitoring)
- [19. Distributed Systems](#19-distributed-systems)
- [20. Software Architecture](#20-software-architecture)
- [21. Automation and Robotics](#21-automation-and-robotics)
- [22. Blockchain and Web3](#22-blockchain-and-web3)
- [23. Digital Business and E-commerce](#23-digital-business-and-e-commerce)
- [24. Research and Emerging Technology](#24-research-and-emerging-technology)
- [25. Healthcare](#25-healthcare)
- [26. Banking and Finance](#26-banking-and-finance)
- [Reference Links](#reference-links)

---

## How to Use This Guide

1. Read the **question**, answer it aloud, then compare with the **answer**.
2. Use the **platform lens** to connect theory to real-world systems.
3. Study the Mermaid diagrams as architecture sketches—not exact production designs.
4. Run the code snippets in a local project or playground; adapt them to your stack.

**Answer pattern:** `What is it? -> Why does it matter? -> Trade-off/constraint -> Example`.

---

## Application Lens

| Application | Primary data | Typical interview themes |
|---|---|---|
| Amazon | Orders, catalog, clicks, inventory, payments | E-commerce, availability, caching, search, fraud |
| YouTube | Video, metadata, watch history, engagement | Streaming, CDN, recommendations, video processing |
| GitHub | Repositories, commits, issues, pull requests, CI logs | Git, APIs, permissions, distributed storage, observability |
| Google Maps | Locations, routes, traffic, imagery, reviews | Geospatial indexing, real-time streams, map tiles, routing |
| Netflix | Viewing history, video assets, device telemetry | Personalization, streaming, edge delivery, resilience |
| Wearables | Heart rate, steps, sleep, GPS, sensor events | Edge processing, privacy, low power, time-series data |

---

## Data Journey Architecture

```mermaid
flowchart LR
    A[Device / App] -->|Capture| B[Ingestion]
    B --> C[Validation & Enrichment]
    C --> D[(Operational Store)]
    C --> E[(Data Lake / Warehouse)]
    D --> F[APIs / Products]
    E --> G[Analytics / ML]
    F --> H[Users]
    G --> F
    I[Security & Privacy] -. controls .-> B
    I -. controls .-> D
    I -. controls .-> E
    J[Observability] -. monitors .-> B
    J -. monitors .-> F
```

**Typical platform examples**

```mermaid
flowchart TB
    U[User] --> A[Amazon: browse / buy]
    U --> Y[YouTube: watch / upload]
    U --> G[GitHub: commit / review]
    U --> M[Google Maps: navigate]
    U --> N[Netflix: stream]
    U --> W[Wearable: sense / sync]
    A --> X[APIs + databases + search]
    Y --> X
    G --> X
    M --> X
    N --> X
    W --> X
    X --> O[Analytics + ML + observability]
```

---

## 1. Devices and Hardware

**Platform lens:** wearable sensors, Amazon smart devices, YouTube/Netflix clients, GitHub runners, Google Maps navigation devices.

1. **Q: What is an embedded system?**  
   **A:** A dedicated computer designed for a specific function, often with constrained CPU, memory, power, and real-time requirements. Wearables use embedded systems to sample sensors and process events locally.

2. **Q: What is the difference between CPU, GPU, and NPU?**  
   **A:** CPUs handle general-purpose control; GPUs parallelize throughput workloads; NPUs accelerate neural-network operations. A phone may use all three for UI, graphics, and on-device ML.

3. **Q: What is edge computing?**  
   **A:** Processing data near its source to reduce latency, bandwidth, and cloud dependency. A wearable can detect a fall locally before syncing summary data.

4. **Q: Why does hardware choice matter for data systems?**  
   **A:** CPU, RAM, storage, network, and accelerators determine throughput, latency, and cost. Netflix’s delivery and YouTube’s transcoding are hardware-sensitive workloads.

5. **Q: What is the difference between volatile and non-volatile memory?**  
   **A:** Volatile memory (RAM) loses data when power is removed; non-volatile storage (SSD/flash) persists data. Systems use RAM for fast work and storage for durable state.

6. **Q: What is an IoT sensor?**  
   **A:** A device that observes a physical quantity and converts it to a digital signal. GPS, accelerometer, temperature, and camera sensors produce streams with different quality and frequency.

7. **Q: What is a device driver?**  
   **A:** Software that translates OS requests into hardware-specific commands. It isolates applications from chipset details and manages interrupts and I/O.

8. **Q: What is telemetry?**  
   **A:** Automatically collected device measurements and events sent for monitoring or analysis. Google Maps uses location/traffic telemetry; wearables send health and battery telemetry.

9. **Q: What is a hardware abstraction layer (HAL)?**  
   **A:** A boundary that exposes a stable API for hardware features. It lets applications remain portable when sensors or chipsets change.

10. **Q: How should device data be protected?**  
    **A:** Encrypt data in transit and at rest, authenticate the device, minimize collection, support secure updates, and provide revocation. Privacy is especially important for wearable health data.

---

## 2. Operating Systems

**Platform lens:** Android/iOS clients, Linux servers, Windows/macOS developer machines, embedded wearable OS, GitHub-hosted runners.

1. **Q: What is the role of an operating system?**  
   **A:** It manages CPU, memory, devices, files, processes, and security, exposing stable APIs to applications.

2. **Q: What is a process vs. a thread?**  
   **A:** A process has an independent address space; threads share a process’s memory. Threads are lighter, but shared state requires synchronization.

3. **Q: What is virtual memory?**  
   **A:** A memory abstraction that maps virtual addresses to physical memory and isolates processes. It enables paging, protection, and efficient memory use.

4. **Q: What is a system call?**  
   **A:** A controlled request from user space to the kernel, such as opening a file or sending network data. It provides a security and abstraction boundary.

5. **Q: What is scheduling?**  
   **A:** The OS decides which runnable task gets CPU time. Fairness, latency, throughput, and priority are common goals.

6. **Q: What is deadlock?**  
   **A:** A cycle where tasks wait forever for resources held by each other. Prevention, avoidance, detection, or ordered locking can resolve it.

7. **Q: What is a file system?**  
   **A:** It organizes persistent blocks into files and directories, handling metadata, allocation, permissions, and recovery.

8. **Q: What is a container’s relationship to the OS?**  
   **A:** Containers share a host kernel but isolate processes, filesystems, and resources through namespaces and cgroups. They are lighter than VMs but not a separate kernel.

9. **Q: What is a real-time OS?**  
   **A:** An OS designed to meet deterministic timing deadlines. It is used in robotics and some wearable/medical controls where timing matters.

10. **Q: Why do servers commonly use Linux?**  
    **A:** Linux offers strong process/networking support, mature tooling, broad hardware/cloud compatibility, and a large ecosystem. It is common in cloud and container environments.

```bash
# Inspect process, memory, and I/O quickly
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head
free -h
df -h
```

---

## 3. Application Ecosystem

**Platform lens:** Amazon e-commerce, YouTube/Netflix streaming, GitHub collaboration, Google Maps navigation, wearable companion apps.

1. **Q: What is SaaS?**  
   **A:** Software delivered over the internet on a subscription or usage model. GitHub is an example of a SaaS collaboration platform.

2. **Q: What is a web app vs. a native app?**  
   **A:** Web apps run in a browser; native apps are compiled for a platform. Native apps can access richer device APIs, while web apps are easier to distribute.

3. **Q: What is a progressive web app (PWA)?**  
   **A:** A web app using responsive UI, service workers, and manifests to support offline or app-like behavior. It is useful when installability matters without separate native builds.

4. **Q: What is a desktop app?**  
   **A:** An application installed and run on a desktop OS. GitHub Desktop provides a native workflow around Git repositories.

5. **Q: What is a mobile app?**  
   **A:** An app designed for a phone/tablet OS, often using touch UI and device services such as GPS, camera, and biometrics.

6. **Q: What is an enterprise application?**  
   **A:** Software supporting organizational processes such as ERP, CRM, HR, and supply chain. It emphasizes identity, auditability, integration, and governance.

7. **Q: What is a platform ecosystem?**  
   **A:** A set of products, APIs, developers, and third parties that create value around a core service. Amazon and GitHub both rely on ecosystem integrations.

8. **Q: What is an API-first application?**  
   **A:** An application designed around stable, documented APIs before UI or clients. It supports multiple clients and integrations.

9. **Q: What is a plugin or extension?**  
   **A:** Optional code that extends a host application through a defined interface. It increases capability but introduces security and compatibility risk.

10. **Q: How do applications scale differently?**  
    **A:** Read-heavy apps use caches/CDNs; write-heavy apps need partitioning and durable queues; real-time apps need low-latency streaming. Amazon, YouTube, and Google Maps have different dominant bottlenecks.

---

## 4. Frontend Engineering

**Platform lens:** Amazon catalog/search UI, YouTube player, GitHub repository UI, Google Maps map canvas, Netflix catalog, wearable companion dashboards.

1. **Q: What is the critical rendering path?**  
   **A:** The browser sequence for parsing HTML/CSS, building render trees, layout, and painting. Reducing blocking resources improves first render.

2. **Q: What is responsive design?**  
   **A:** A layout that adapts to viewport size and device capabilities. Breakpoints, flexible grids, and media queries are common techniques.

3. **Q: What is accessibility (a11y)?**  
   **A:** Designing interfaces usable by people with disabilities. Use semantic HTML, keyboard support, focus management, contrast, captions, and screen-reader labels.

4. **Q: What is SSR vs. CSR?**  
   **A:** Server-side rendering produces HTML on the server; client-side rendering builds UI in the browser. SSR helps initial load/SEO; CSR can improve subsequent interactions.

5. **Q: What is hydration?**  
   **A:** Attaching client-side event logic to server-rendered HTML. It can reduce blank screens but requires matching server/client state.

6. **Q: What is a component?**  
   **A:** A reusable UI unit with inputs, state, behavior, and output. Components improve consistency and testing but can become overly coupled.

7. **Q: What is state management?**  
   **A:** The strategy for storing and updating UI/application state. Local state suits a component; shared state needs a clear store or server-state library.

8. **Q: What is a virtual DOM?**  
   **A:** An in-memory UI representation used to calculate minimal updates to the real DOM. It simplifies rendering but is not inherently faster than targeted DOM updates.

9. **Q: What is a CDN in frontend delivery?**  
   **A:** A distributed cache that serves static assets near users. It reduces latency and origin load for images, JS, CSS, and video.

10. **Q: How do you optimize frontend performance?**  
    **A:** Measure Core Web Vitals, reduce JS, lazy-load, compress images, cache assets, preconnect, and avoid layout shifts. Prioritize actual user metrics.

```html
<!-- Accessible, keyboard-friendly action -->
<button type="button" aria-label="Add item to cart">
  Add to cart
</button>
```

```javascript
// Abort stale requests when a search changes
const controller = new AbortController();
fetch(`/search?q=${encodeURIComponent(query)}`, {
  signal: controller.signal
});
```

---

## 5. Backend Engineering

**Platform lens:** Amazon order APIs, YouTube uploads, GitHub REST/GraphQL APIs, Google Maps routing, Netflix playback APIs, wearable sync.

1. **Q: What is a REST API?**  
   **A:** An HTTP API using resource-oriented URLs and standard methods. It is simple and cache-friendly but may require multiple requests for complex views.

2. **Q: What is GraphQL?**  
   **A:** A query language where clients request selected fields from a typed schema. It reduces over-fetching but adds complexity around caching, authorization, and query cost.

3. **Q: What is a monolith vs. microservices?**  
   **A:** A monolith deploys as one unit; microservices deploy independently. Microservices improve independent scaling but increase network, data, and operational complexity.

4. **Q: What is idempotency?**  
   **A:** Repeating the same operation produces the same result. Payment and order APIs use idempotency keys to avoid duplicate charges or orders after retries.

5. **Q: What is a transaction?**  
   **A:** A group of operations that succeeds or fails atomically under ACID guarantees. Distributed transactions are harder and often replaced by sagas/outbox patterns.

6. **Q: What is authentication vs. authorization?**  
   **A:** Authentication proves identity; authorization decides permitted actions. GitHub uses both for repository access.

7. **Q: What is a rate limiter?**  
   **A:** A control that restricts request volume by user, API key, IP, or route. Token-bucket and leaky-bucket algorithms are common.

8. **Q: What is a circuit breaker?**  
   **A:** A component that stops calling a failing dependency after a threshold, allowing recovery. It prevents cascading failures.

9. **Q: What is an API gateway?**  
   **A:** A common entry point for routing, authentication, rate limiting, and observability. It simplifies clients but can become a bottleneck.

10. **Q: How do you make a backend reliable?**  
    **A:** Use timeouts, retries with jitter, bulkheads, circuit breakers, health checks, durable queues, idempotency, and observability. Define failure budgets and test degraded behavior.

```python
from functools import lru_cache

@lru_cache(maxsize=1024)
def get_catalog_item(item_id: str):
    return catalog_repository.find(item_id)
```

```json
{
  "Idempotency-Key": "order-123-attempt-1",
  "Content-Type": "application/json"
}
```

---

## 6. Databases and Storage

**Platform lens:** Amazon catalog/orders, YouTube metadata, GitHub Git objects, Google Maps geospatial data, Netflix viewing history, wearable time series.

1. **Q: What is ACID?**  
   **A:** Atomicity, consistency, isolation, and durability describe reliable transactions. ACID is important for payments and inventory updates.

2. **Q: What is BASE?**  
   **A:** Basically available, soft state, eventual consistency describes systems that favor availability and tolerate temporary inconsistency.

3. **Q: What is normalization?**  
   **A:** Structuring tables to reduce duplication and anomalies. It improves consistency but can require joins; denormalization may improve read performance.

4. **Q: What is indexing?**  
   **A:** A data structure that speeds lookup by maintaining ordered/hashed keys. Indexes improve reads but cost write time and storage.

5. **Q: What is a primary key?**  
   **A:** A unique identifier for a row. It should be stable and non-null; generated IDs are common for distributed systems.

6. **Q: What is SQL vs. NoSQL?**  
   **A:** SQL databases use relational schemas and query languages; NoSQL covers document, key-value, columnar, and graph stores optimized for specific access patterns.

7. **Q: What is sharding?**  
   **A:** Partitioning data across nodes by a shard key. It scales writes/storage but increases cross-shard queries and rebalancing complexity.

8. **Q: What is replication?**  
   **A:** Keeping copies of data on multiple nodes for availability and read scaling. Leader/follower replication introduces consistency and failover trade-offs.

9. **Q: What is a data lake vs. a warehouse?**  
   **A:** A lake stores raw data in flexible formats; a warehouse stores modeled, governed data optimized for analytics. They may be used together.

10. **Q: How do you choose a database?**  
    **A:** Start from access patterns, consistency, scale, latency, query shape, durability, and operations. Avoid choosing by popularity alone.

```sql
-- Composite index matches common order lookup
CREATE INDEX idx_orders_customer_created
ON orders(customer_id, created_at DESC);

SELECT * FROM orders
WHERE customer_id = 'c_42'
ORDER BY created_at DESC
LIMIT 20;
```

```javascript
// Key-value cache with a bounded TTL
await redis.set(`item:${id}`, JSON.stringify(item), "EX", 300);
```

---

## 7. Infrastructure

**Platform lens:** Amazon/AWS services, YouTube/Netflix delivery infrastructure, GitHub runners, Google Maps compute, wearable gateways.

1. **Q: What is virtualization?**  
   **A:** Abstracting physical resources into virtual machines managed by a hypervisor. It improves utilization and isolation.

2. **Q: What is a container?**  
   **A:** A packaged process with dependencies and isolated namespaces. Containers improve portability but share the host kernel.

3. **Q: What is a server?**  
   **A:** A computer/process that accepts requests and provides a service. It may be physical, virtual, or ephemeral.

4. **Q: What is horizontal vs. vertical scaling?**  
   **A:** Horizontal scaling adds nodes; vertical scaling adds resources to a node. Horizontal scaling improves fault tolerance but needs distributed design.

5. **Q: What is a load balancer?**  
   **A:** A component that distributes traffic across healthy targets. It supports availability and scale, with algorithms such as round robin or least connections.

6. **Q: What is a reverse proxy?**  
   **A:** A server that receives client requests and forwards them to backend services. It can provide TLS, caching, compression, and routing.

7. **Q: What is a data center?**  
   **A:** A facility with compute, storage, networking, power, cooling, and physical security. Regions and availability zones reduce correlated failure.

8. **Q: What is infrastructure as code (IaC)?**  
   **A:** Defining infrastructure in version-controlled configuration. It improves repeatability and review but requires drift detection and secure state handling.

9. **Q: What is a capacity plan?**  
   **A:** A forecast of required resources based on demand, growth, latency, and failure scenarios. It should include headroom and load tests.

10. **Q: What is a single point of failure?**  
    **A:** A component whose failure stops the system. Remove it through redundancy, failover, and multi-zone/multi-region design when justified.

```yaml
# Minimal container service definition
services:
  api:
    image: example/api:1.0
    ports:
      - "8080:8080"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
```

---

## 8. Cloud Computing

**Platform lens:** AWS/Azure/GCP services supporting Amazon, YouTube, GitHub, Google Maps, Netflix, and wearable backends.

1. **Q: What are IaaS, PaaS, and SaaS?**  
   **A:** IaaS supplies virtual infrastructure, PaaS supplies a managed application platform, and SaaS supplies complete software. Responsibility shifts toward the provider as abstraction rises.

2. **Q: What is a region vs. availability zone?**  
   **A:** A region is a geographic cloud area; availability zones are isolated locations within it. Multi-AZ designs tolerate local failures.

3. **Q: What is serverless?**  
   **A:** A managed execution model where the provider allocates capacity and scales instances automatically. It reduces operations but has cold starts and execution limits.

4. **Q: What is managed storage?**  
   **A:** A provider-operated service for durable objects, blocks, or files. It offers durability and APIs but requires lifecycle, encryption, and cost controls.

5. **Q: What is autoscaling?**  
   **A:** Automatically changing capacity based on metrics or schedules. Use safe thresholds and cooldowns to avoid oscillation.

6. **Q: What is a cloud VPC?**  
   **A:** A logically isolated virtual network with subnets, routing, and security controls. Private subnets and endpoints limit exposure.

7. **Q: What is a managed database?**  
   **A:** A database where the provider handles provisioning, backups, patching, and often failover. Teams retain schema, query, and capacity responsibility.

8. **Q: What is a hybrid cloud?**  
   **A:** A mix of on-premises and cloud environments. It supports regulatory or migration needs but introduces network, identity, and operational complexity.

9. **Q: What is cloud cost optimization?**  
   **A:** Matching resource usage to demand through right-sizing, reservations, autoscaling, storage tiers, and tagging. Cost is a system requirement, not only a finance task.

10. **Q: What is multi-cloud?**  
    **A:** Using multiple cloud providers. It can reduce provider lock-in or meet regional requirements, but portability and operations are difficult.

```text
Public subnet  -> load balancer -> API service
Private subnet -> database / cache
Private endpoint -> object storage
```

---

## 9. AI and Machine Learning

**Platform lens:** Amazon recommendations, YouTube ranking, GitHub Copilot/code search, Google Maps traffic/routing, Netflix personalization, wearable health insights.

1. **Q: What is supervised learning?**  
   **A:** Learning a mapping from labeled examples to outputs. Classification and regression are common supervised tasks.

2. **Q: What is unsupervised learning?**  
   **A:** Finding structure in unlabeled data, such as clusters or anomalies. It can reveal patterns but requires careful evaluation.

3. **Q: What is a recommendation system?**  
   **A:** A system that ranks items for a user using preferences, behavior, context, and item features. Candidate generation and ranking are common stages.

4. **Q: What is overfitting?**  
   **A:** A model learns training noise and performs poorly on unseen data. Regularization, validation, more data, and simpler models can help.

5. **Q: What is precision vs. recall?**  
   **A:** Precision is the fraction of predicted positives that are correct; recall is the fraction of actual positives found. Choose based on the cost of false positives vs. false negatives.

6. **Q: What is a feature?**  
   **A:** An input representation used by a model. Features can be numeric, categorical, text, image, or derived from behavior.

7. **Q: What is a training-serving skew?**  
   **A:** A mismatch between training and production feature processing. It causes models to behave differently after deployment.

8. **Q: What is an LLM?**  
   **A:** A large language model trained to predict or generate language from context. It is useful for summarization and coding assistance but can hallucinate.

9. **Q: What is RAG?**  
   **A:** Retrieval-augmented generation retrieves relevant documents and supplies them as context to a model. It improves grounding but depends on retrieval quality.

10. **Q: How do you evaluate ML in production?**  
    **A:** Track offline metrics, online experiments, drift, latency, cost, and user outcomes. Include fairness, privacy, and rollback plans.

```python
from sklearn.metrics import precision_score, recall_score

precision = precision_score(y_true, y_pred)
recall = recall_score(y_true, y_pred)
```

```mermaid
flowchart LR
    Q[User query] --> R[Retriever]
    R --> D[(Knowledge base)]
    D --> C[Context]
    Q --> L[LLM]
    C --> L
    L --> A[Grounded answer]
```

---

## 10. Quantum Computing

**Platform lens:** future optimization for routing, logistics, chemistry, cryptography, and ML—not a replacement for everyday cloud workloads.

1. **Q: What is a qubit?**  
   **A:** A quantum information unit whose state can be a superposition of `0` and `1` until measured. Its state is represented by amplitudes, not an ordinary probabilistic bit.

2. **Q: What is superposition?**  
   **A:** A qubit’s state can combine basis states. Measurement yields a result according to probabilities; it does not give all values simultaneously.

3. **Q: What is entanglement?**  
   **A:** A correlated state shared by qubits where the whole system cannot be described by independent states. It enables quantum protocols but does not transmit messages faster than light.

4. **Q: What is quantum interference?**  
   **A:** Probability amplitudes combine constructively or destructively. Algorithms use interference to amplify desired outcomes.

5. **Q: What is a quantum gate?**  
   **A:** A reversible operation that changes qubit states. Gates are the quantum analogue of classical logic operations.

6. **Q: What is a quantum circuit?**  
   **A:** A sequence of gates and measurements acting on qubits. Circuit depth and gate count affect noise and execution time.

7. **Q: What is quantum decoherence?**  
   **A:** Loss of quantum information because a system interacts with its environment. It limits circuit depth and reliability.

8. **Q: What is quantum error correction?**  
   **A:** Encoding logical qubits across multiple physical qubits to detect and correct errors. It requires substantial overhead.

9. **Q: What is quantum advantage?**  
   **A:** A demonstrated task where a quantum system outperforms the best known classical approach. Practical, useful advantage is task-specific.

10. **Q: Where might quantum computing help?**  
    **A:** Potential areas include chemistry simulation, optimization, factoring-related cryptography, and certain ML subproblems. Most applications remain experimental.

```text
|0> --H--o--M
         |
|0> -----X--M
```

---

## 11. DevOps and Platform Engineering

**Platform lens:** GitHub Actions, containerized Amazon/YouTube/Netflix services, Google Maps deploys, wearable backend releases.

1. **Q: What is CI/CD?**  
   **A:** Continuous integration repeatedly builds/tests changes; continuous delivery/deployment safely releases them. CI/CD reduces integration risk and manual work.

2. **Q: What is Git?**  
   **A:** A distributed version-control system that tracks snapshots and branches. It enables collaboration and review but does not replace backups or approvals.

3. **Q: What is a Git branch?**  
   **A:** An independent line of development pointing to a commit. Short-lived feature branches reduce integration conflicts.

4. **Q: What is Docker?**  
   **A:** A toolchain for building and running container images. Images include application files and dependencies, while runtime configuration remains separate.

5. **Q: What is Kubernetes?**  
   **A:** A platform for scheduling, scaling, and managing containerized workloads. It provides declarative desired state and self-healing.

6. **Q: What is Infrastructure as Code?**  
   **A:** Version-controlled declarative infrastructure definitions. Terraform and cloud templates are common examples.

7. **Q: What is a deployment strategy?**  
   **A:** A method for releasing code, such as rolling, blue/green, or canary. Strategies trade speed, cost, rollback ease, and traffic overlap.

8. **Q: What is a build artifact?**  
   **A:** An immutable output produced by a build, such as a container image or package. Promote the same artifact across environments.

9. **Q: What is a platform team?**  
   **A:** A team that builds reusable internal developer capabilities such as CI/CD, templates, environments, and observability. The goal is developer productivity with guardrails.

10. **Q: What is a rollback?**  
    **A:** Reverting to a known-good version or configuration. Reliable rollbacks require compatible schemas, immutable artifacts, and tested procedures.

```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm test
```

---

## 12. Cybersecurity and Privacy

**Platform lens:** Amazon payments, YouTube account safety, GitHub repository access, Google Maps location privacy, Netflix accounts, wearable health privacy.

1. **Q: What is the CIA triad?**  
   **A:** Confidentiality, integrity, and availability. Security design should protect data secrecy, correctness, and service continuity.

2. **Q: What is encryption at rest vs. in transit?**  
   **A:** At-rest encryption protects stored data; in-transit encryption protects network traffic. Both are needed, with keys managed separately.

3. **Q: What is authentication vs. authorization?**  
   **A:** Authentication establishes identity; authorization grants permissions. MFA strengthens authentication, while least privilege limits authorization.

4. **Q: What is IAM?**  
   **A:** Identity and access management controls identities, roles, permissions, and lifecycle. It should support least privilege and review.

5. **Q: What is a vulnerability vs. a threat?**  
   **A:** A vulnerability is a weakness; a threat is a potential cause of harm. Risk combines likelihood and impact.

6. **Q: What is a zero-day?**  
   **A:** A vulnerability unknown to the vendor or without a patch. Mitigation relies on defense-in-depth and rapid detection.

7. **Q: What is phishing?**  
   **A:** Social engineering that tricks users into revealing credentials or performing unsafe actions. MFA, training, and phishing-resistant authentication help.

8. **Q: What is a DDoS attack?**  
   **A:** An attack that overwhelms a service with traffic. CDN, rate limits, autoscaling, and upstream filtering can mitigate but not eliminate impact.

9. **Q: What is privacy by design?**  
   **A:** Building data minimization, consent, purpose limitation, deletion, and security into a system from the beginning.

10. **Q: What is a security incident response lifecycle?**  
    **A:** Prepare, detect, contain, eradicate, recover, and learn. Preserve evidence and communicate clearly during incidents.

```text
Trust boundaries:
Client -> TLS -> API gateway -> authenticated service
                              -> least-privilege IAM -> database
```

---

## 13. Networking and Communication

**Platform lens:** Amazon APIs, YouTube/Netflix streaming, GitHub Git/HTTPS, Google Maps map tiles/routing, wearable sync.

1. **Q: What is TCP vs. UDP?**  
   **A:** TCP provides ordered, reliable delivery; UDP is lightweight and best-effort. HTTP usually uses TCP; real-time media may use UDP.

2. **Q: What is HTTP?**  
   **A:** An application protocol for request/response communication. HTTP/2 multiplexes streams; HTTP/3 uses QUIC over UDP.

3. **Q: What is DNS?**  
   **A:** A distributed naming system that resolves hostnames to IP addresses and other records. Caching and TTLs affect propagation and availability.

4. **Q: What is an IP address?**  
   **A:** A network-layer identifier for a host/interface. IPv4 is 32-bit; IPv6 is 128-bit and provides a much larger address space.

5. **Q: What is a subnet?**  
   **A:** A logical portion of an IP network. Subnets organize addressing and enforce routing/security boundaries.

6. **Q: What is a firewall?**  
   **A:** A control that permits or denies traffic based on rules. It is one layer of defense, not a complete security solution.

7. **Q: What is a proxy?**  
   **A:** An intermediary for requests. Forward proxies represent clients; reverse proxies represent servers.

8. **Q: What is TLS?**  
   **A:** A protocol providing encryption, integrity, and server authentication. Certificates establish identity through a trust chain.

9. **Q: What is a CDN?**  
   **A:** A distributed network that caches content near users. It improves latency and availability for static assets and video.

10. **Q: What is network latency vs. bandwidth?**  
    **A:** Latency is delay; bandwidth is capacity over time. A high-bandwidth link can still have high latency.

```bash
# Basic network diagnostics
nslookup example.com
ping example.com
curl -I https://example.com
traceroute example.com
```

---

## 14. Data Engineering

**Platform lens:** Amazon sales data, YouTube watch events, GitHub audit/CI events, Google Maps traffic streams, Netflix viewing events, wearable sensor streams.

1. **Q: What is ETL vs. ELT?**  
   **A:** ETL transforms before loading; ELT loads raw data then transforms in the warehouse. ELT is common when storage/compute are cheap and flexible.

2. **Q: What is a data pipeline?**  
   **A:** A sequence that moves and transforms data from source to destination. Reliable pipelines have validation, retries, lineage, and monitoring.

3. **Q: What is batch vs. streaming processing?**  
   **A:** Batch processes bounded groups; streaming processes continuous events. Streaming has lower latency but harder ordering and recovery semantics.

4. **Q: What is schema-on-read vs. schema-on-write?**  
   **A:** Schema-on-read interprets data when queried; schema-on-write validates during ingestion. The trade-off is flexibility vs. early correctness.

5. **Q: What is data lineage?**  
   **A:** Metadata describing where data came from and how it changed. It supports debugging, impact analysis, and compliance.

6. **Q: What is data quality?**  
   **A:** Correctness, completeness, freshness, uniqueness, validity, and consistency. Quality checks should be close to ingestion and business-critical transformations.

7. **Q: What is exactly-once processing?**  
   **A:** A guarantee that each logical effect is applied once despite retries. It often requires transactional sinks or idempotent writes.

8. **Q: What is a late-arriving event?**  
   **A:** An event that arrives after its expected event-time window. Watermarks and allowed lateness determine how to update aggregates.

9. **Q: What is a data lakehouse?**  
   **A:** A design combining lake-scale storage with warehouse-style transactions, schema enforcement, and governance.

10. **Q: How do you handle pipeline failures?**  
    **A:** Use retry with backoff, dead-letter queues, checkpoints, idempotency, replay, and alerts. Define recovery objectives and preserve raw data.

```python
def validate_event(event):
    required = {"user_id", "event_type", "event_time"}
    missing = required - event.keys()
    if missing:
        raise ValueError(f"missing fields: {sorted(missing)}")
    return event
```

```mermaid
flowchart LR
    S[Sources] --> I[Ingestion]
    I --> V[Validate]
    V -->|valid| T[Transform]
    V -->|invalid| D[Dead-letter queue]
    T --> W[(Warehouse)]
    T --> L[(Lake)]
```

---

## 15. Analytics and Business Intelligence

**Platform lens:** Amazon sales/inventory, YouTube engagement, GitHub adoption, Google Maps traffic, Netflix viewing, wearable wellness trends.

1. **Q: What is a KPI?**  
   **A:** A measurable indicator tied to a business goal. A KPI needs a clear definition, owner, cadence, and target.

2. **Q: What is a dashboard?**  
   **A:** A visual summary of metrics for monitoring or decisions. Good dashboards prioritize key questions and avoid misleading chart density.

3. **Q: What is descriptive vs. diagnostic analytics?**  
   **A:** Descriptive analytics says what happened; diagnostic analytics investigates why. Predictive and prescriptive analytics forecast and recommend actions.

4. **Q: What is a metric vs. a dimension?**  
   **A:** A metric is a measurable value (revenue); a dimension is a grouping attribute (region or device). The same metric can have different grain.

5. **Q: What is a star schema?**  
   **A:** A fact table connected to dimension tables. It simplifies common BI queries but duplicates descriptive values.

6. **Q: What is a fact table?**  
   **A:** A table containing measurable events or snapshots at a defined grain. Example: one row per order item.

7. **Q: What is a semantic layer?**  
   **A:** A reusable definition of metrics, dimensions, joins, and access rules. It keeps dashboards consistent.

8. **Q: What is data drift?**  
   **A:** A change in data distribution or meaning over time. It can invalidate reports or ML models.

9. **Q: What is a cohort?**  
   **A:** A group of users sharing a starting attribute or time. Cohorts are useful for retention and lifecycle analysis.

10. **Q: What makes a BI report trustworthy?**  
    **A:** Clear metric definitions, lineage, freshness, tested transformations, access controls, and reconciliation to source totals.

```sql
SELECT
  date_trunc('day', created_at) AS day,
  COUNT(*) AS orders,
  SUM(amount) AS revenue
FROM orders
WHERE created_at >= CURRENT_DATE - INTERVAL '30 days'
GROUP BY 1
ORDER BY 1;
```

---

## 16. Multimedia and Digital Content

**Platform lens:** YouTube/Netflix video, Amazon images, GitHub README assets, Google Maps imagery, wearable camera/sensor media.

1. **Q: What is transcoding?**  
   **A:** Converting media into a different codec, resolution, or bitrate. It supports device compatibility and adaptive streaming.

2. **Q: What is adaptive bitrate streaming?**  
   **A:** A player selects video chunks at a quality matching network and device conditions. It reduces buffering but requires multiple renditions.

3. **Q: What is a codec?**  
   **A:** An algorithm that encodes and decodes media. Better compression reduces bandwidth but may increase encoding/decoding cost.

4. **Q: What is a container format?**  
   **A:** A file structure that holds encoded streams and metadata, such as MP4. A container is distinct from the codec.

5. **Q: What is a CDN for media?**  
   **A:** A distributed cache that stores and serves video chunks near users. It reduces origin load and playback latency.

6. **Q: What is DRM?**  
   **A:** Digital rights management controls copying and playback of protected media. It adds licensing, key management, and client complexity.

7. **Q: What is image optimization?**  
   **A:** Serving appropriate dimensions, formats, compression, and lazy loading. It reduces bandwidth and improves page speed.

8. **Q: What is 3D rendering?**  
   **A:** Producing a 2D image from 3D geometry, lighting, and cameras. Real-time rendering uses GPUs and optimized asset pipelines.

9. **Q: What is AR vs. VR?**  
   **A:** AR overlays digital content on the real world; VR replaces the user’s view with a virtual environment. Both require tracking and low latency.

10. **Q: How do you protect user-generated media?**  
    **A:** Scan uploads, enforce policies, moderate, control access, preserve audit trails, and provide reporting. Consider privacy and false positives.

```text
Upload -> virus scan -> transcode -> thumbnails -> CDN
                         -> moderation -> metadata index
```

---

## 17. Software Testing and Quality

**Platform lens:** Amazon checkout, YouTube playback, GitHub pull requests, Google Maps routing, Netflix streaming, wearable firmware.

1. **Q: What is a unit test?**  
   **A:** A test of a small behavior in isolation. It is fast and focused but does not verify integration boundaries.

2. **Q: What is an integration test?**  
   **A:** A test of interaction between components, such as an API and database. It catches contract and configuration failures.

3. **Q: What is end-to-end testing?**  
   **A:** A test of a complete user journey through multiple components. It has high confidence but can be slow and flaky.

4. **Q: What is test coverage?**  
   **A:** A measure of code or branches exercised by tests. Coverage is useful feedback but not proof of correctness.

5. **Q: What is a mock vs. a stub?**  
   **A:** A stub supplies predefined responses; a mock verifies interactions. Prefer test doubles only where external dependencies are difficult or nondeterministic.

6. **Q: What is a flaky test?**  
   **A:** A test with inconsistent outcomes unrelated to code changes. Typical causes include timing, shared state, network, and nondeterministic ordering.

7. **Q: What is shift-left testing?**  
   **A:** Moving validation earlier into development and CI. It reduces feedback time but does not remove later production validation.

8. **Q: What is performance testing?**  
   **A:** Measuring latency, throughput, resource usage, and stability under load. Include realistic traffic, data, and failure scenarios.

9. **Q: What is a canary release?**  
   **A:** A small traffic slice receives a release before wider rollout. Metrics and rollback criteria determine whether to expand.

10. **Q: What is quality engineering?**  
    **A:** A systemic practice of defining quality risks, automating checks, and improving feedback. Quality belongs to the whole team.

```javascript
test("checkout rejects an empty cart", async () => {
  await expect(checkout([])).rejects.toThrow("Cart is empty");
});
```

---

## 18. Observability and Monitoring

**Platform lens:** Amazon availability, YouTube playback errors, GitHub Actions, Google Maps traffic, Netflix stream health, wearable sync.

1. **Q: What are logs, metrics, and traces?**  
   **A:** Logs are discrete events; metrics are time-series measurements; traces show request flow across services. Together they support diagnosis.

2. **Q: What is observability?**  
   **A:** The ability to understand internal state from external telemetry. It is stronger than dashboard-only monitoring.

3. **Q: What is an alert?**  
   **A:** A notification triggered by a condition, usually an SLO breach or symptom. Alerts should be actionable and low-noise.

4. **Q: What is an SLI?**  
   **A:** A service-level indicator, such as successful request percentage or p95 latency. It measures a user-visible property.

5. **Q: What is an SLO?**  
   **A:** A target for an SLI over a time window, such as 99.9% successful requests. It defines acceptable reliability.

6. **Q: What is an SLA?**  
   **A:** A contractual agreement about service performance and remedies. An SLA should be based on achievable SLOs.

7. **Q: What is p95/p99 latency?**  
   **A:** A percentile showing that 95%/99% of requests complete within a threshold. Percentiles reveal tail latency missed by averages.

8. **Q: What is distributed tracing?**  
   **A:** Correlating spans across services using a trace ID. It identifies slow or failing hops in a request.

9. **Q: What is telemetry cardinality?**  
   **A:** The number of unique label combinations in metrics. High cardinality can increase cost and reduce query performance.

10. **Q: What is an incident runbook?**  
    **A:** A tested operational procedure for diagnosing or mitigating a known failure. It should include owners, commands, rollback, and escalation.

```text
SLO example:
99.9% of checkout requests succeed over 28 days
Error budget: 0.1% = ~4h 1m in 28 days
```

---

## 19. Distributed Systems

**Platform lens:** Amazon inventory, YouTube metadata, GitHub repository replicas, Google Maps traffic, Netflix streaming, wearable event ingestion.

1. **Q: What is a distributed system?**  
   **A:** Multiple independent nodes coordinate over a network to provide a service. Partial failure and network uncertainty are normal.

2. **Q: What is the CAP theorem?**  
   **A:** Under a network partition, a system must trade consistency and availability. It is a high-level constraint, not a three-way permanent choice.

3. **Q: What is consensus?**  
   **A:** Nodes agree on a value or ordering despite failures. Raft and Paxos are common algorithms.

4. **Q: What is eventual consistency?**  
   **A:** Replicas converge if updates stop and communication resumes. Reads may temporarily see old or conflicting data.

5. **Q: What is a message queue?**  
   **A:** A broker that decouples producers and consumers using durable messages. It improves buffering and isolation but adds ordering and duplicate concerns.

6. **Q: What is event-driven architecture?**  
   **A:** Components communicate through events and reactions. It enables decoupling but can make end-to-end flow and debugging harder.

7. **Q: What is a leader?**  
   **A:** A node that coordinates writes or decisions in a replicated system. Leadership changes require fencing to prevent split-brain.

8. **Q: What is a quorum?**  
   **A:** A minimum subset of replicas that must agree for an operation. Quorums balance availability and consistency.

9. **Q: What is a distributed transaction?**  
   **A:** A transaction spanning multiple services or stores. Two-phase commit is costly; sagas and outbox patterns are common alternatives.

10. **Q: What is an idempotent consumer?**  
    **A:** A consumer that safely processes the same message more than once. Store a deduplication key or use a transactional inbox.

```mermaid
sequenceDiagram
    participant API
    participant DB
    participant Queue
    participant Worker
    API->>DB: Save order + outbox event
    Queue->>Worker: Deliver event
    Worker->>Worker: Deduplicate by event_id
    Worker->>DB: Update shipment state
```

---

## 20. Software Architecture

**Platform lens:** Amazon microservices, YouTube media pipeline, GitHub APIs, Google Maps routing, Netflix resilience, wearable sync.

1. **Q: What is software architecture?**  
   **A:** The high-level structure of components, responsibilities, dependencies, and constraints. It shapes quality attributes such as scale and maintainability.

2. **Q: What is a design pattern?**  
   **A:** A reusable solution to a recurring design problem. Patterns are tools, not mandatory templates.

3. **Q: What is domain-driven design (DDD)?**  
   **A:** Designing software around domain concepts and bounded contexts. It aligns teams and models with business language.

4. **Q: What is a bounded context?**  
   **A:** A boundary where a domain term has a consistent meaning. “Order” may differ between checkout, fulfillment, and analytics.

5. **Q: What is clean architecture?**  
   **A:** A design that keeps business rules independent of frameworks and external systems. Dependencies point toward stable domain abstractions.

6. **Q: What is CQRS?**  
   **A:** Command Query Responsibility Segregation uses separate models for writes and reads. It helps complex domains but adds synchronization complexity.

7. **Q: What is an API contract?**  
   **A:** A documented promise about request/response shape, behavior, errors, versioning, and compatibility. Contracts enable independent teams.

8. **Q: What is a service boundary?**  
   **A:** A separation of ownership, data, and interfaces. A good boundary aligns with a business capability and minimizes cross-service transactions.

9. **Q: What is architectural fitness?**  
   **A:** Automated checks of architecture constraints, such as dependency rules or latency budgets. Fitness functions make quality measurable.

10. **Q: How do you evaluate a design?**  
    **A:** Identify requirements, constraints, failure modes, bottlenecks, data ownership, consistency, security, and operations. Compare alternatives with explicit trade-offs.

```text
Architecture decision record:
Context -> Decision -> Alternatives -> Consequences
```

---

## 21. Automation and Robotics

**Platform lens:** Amazon warehouses, YouTube moderation automation, GitHub bots, Google Maps fleet sensing, Netflix operations, wearable automation.

1. **Q: What is robotics?**  
   **A:** The design and control of machines that sense, plan, and act in the physical world. It combines mechanics, electronics, perception, and software.

2. **Q: What is RPA?**  
   **A:** Robotic process automation uses software bots to perform repetitive digital tasks. It is suited to stable UI/API workflows, not complex judgment.

3. **Q: What is a control loop?**  
   **A:** A loop that senses state, computes an action, and applies it. PID control is a common feedback method.

4. **Q: What is sensor fusion?**  
   **A:** Combining multiple sensors to produce a more reliable estimate. A wearable can combine accelerometer, gyroscope, and GPS.

5. **Q: What is SLAM?**  
   **A:** Simultaneous localization and mapping builds a map while estimating a robot’s position. It is used in autonomous navigation.

6. **Q: What is an actuator?**  
   **A:** A component that converts control signals into physical motion or output, such as motors or valves.

7. **Q: What is autonomy?**  
   **A:** The ability to make decisions and act with limited human intervention. Autonomy levels should be paired with safeguards and handoff rules.

8. **Q: What is a digital twin?**  
   **A:** A virtual representation of a physical system updated with data. It supports simulation, monitoring, and optimization.

9. **Q: What is safety-critical automation?**  
   **A:** Automation whose failure can cause severe harm. It requires redundancy, fail-safe modes, validation, and human oversight.

10. **Q: What is a robot’s perception stack?**  
    **A:** Sensors and algorithms that detect objects, estimate pose, and understand the environment. Confidence and uncertainty must be propagated to planning.

```python
def pid_control(error, integral, previous_error, kp, ki, kd):
    derivative = error - previous_error
    return kp * error + ki * integral + kd * derivative
```

---

## 22. Blockchain and Web3

**Platform lens:** digital payments, provenance, NFTs/content ownership, decentralized applications, and supply-chain traceability.

1. **Q: What is a blockchain?**  
   **A:** An append-only distributed ledger where participants agree on ordered records. It trades scalability and flexibility for auditability and decentralized trust.

2. **Q: What is a block?**  
   **A:** A batch of transactions plus metadata and a reference to the previous block. Consensus determines which block becomes canonical.

3. **Q: What is a smart contract?**  
   **A:** Code deployed on a blockchain that executes deterministic rules. Bugs can be costly because deployed code may be hard to change.

4. **Q: What is a consensus algorithm?**  
   **A:** A method for agreeing on ledger state among distributed nodes. Proof-of-work and proof-of-stake have different security and energy properties.

5. **Q: What is a wallet?**  
   **A:** Software that manages keys and signs transactions. A wallet does not usually store coins; it controls access to on-chain assets.

6. **Q: What is a public key vs. private key?**  
   **A:** A public key identifies/address is shared; a private key signs data and must remain secret. Loss or theft of the private key is irreversible in many systems.

7. **Q: What is a token?**  
   **A:** A programmable on-chain asset or right. Fungible tokens represent interchangeable units; NFTs represent unique items.

8. **Q: What is a decentralized application (dApp)?**  
   **A:** An application whose core logic or state uses decentralized infrastructure. Frontends and metadata may still be centralized.

9. **Q: What is immutability?**  
   **A:** The property that committed records are difficult or impossible to change. It improves auditability but complicates correction and regulation.

10. **Q: When should you use blockchain?**  
    **A:** Use it when multiple mistrusting parties need shared, verifiable state and decentralization is important. A traditional database is often simpler.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract Counter {
    uint256 public value;
    function increment() external { value += 1; }
}
```

---

## 23. Digital Business and E-commerce

**Platform lens:** Amazon ordering, YouTube monetization, GitHub plans, Google Maps ads, Netflix subscriptions, wearable commerce.

1. **Q: What is e-commerce?**  
   **A:** Buying and selling goods/services digitally. Core flows include catalog, cart, checkout, payment, fulfillment, and returns.

2. **Q: What is an order-management system?**  
   **A:** A system that tracks order state across payment, inventory, fulfillment, and cancellation. It coordinates many independent services.

3. **Q: What is inventory consistency?**  
   **A:** Ensuring available stock matches committed/reserved quantities. Overselling is prevented through atomic reservation or controlled reordering.

4. **Q: What is a payment gateway?**  
   **A:** A service that authorizes and processes payment transactions. It should avoid storing sensitive card data directly.

5. **Q: What is PCI DSS?**  
   **A:** A security standard for handling payment card data. Tokenization and hosted payment fields reduce scope.

6. **Q: What is a recommendation engine in commerce?**  
   **A:** A system that ranks products using behavior, similarity, inventory, and context. It must consider relevance, novelty, and business constraints.

7. **Q: What is a conversion funnel?**  
   **A:** A sequence of user steps from discovery to purchase. Funnel analysis identifies drop-off and experiment impact.

8. **Q: What is ERP vs. CRM?**  
   **A:** ERP manages internal operations; CRM manages customer relationships and sales. They share data but have different workflows and ownership.

9. **Q: What is supply-chain visibility?**  
   **A:** Tracking goods, inventory, and status across suppliers and logistics. Event timestamps and identifiers enable exception handling.

10. **Q: What is fraud detection?**  
    **A:** Identifying suspicious transactions using rules, ML, device signals, and behavior. It balances fraud loss against false declines and customer friction.

```mermaid
flowchart LR
    C[Cart] --> O[Order]
    O --> P[Payment]
    O --> I[Inventory]
    P -->|success| F[Fulfillment]
    I -->|reserved| F
    F --> S[Shipment]
```

---

## 24. Research and Emerging Technology

**Platform lens:** edge computing, digital twins, spatial computing, bioinformatics, and future platform experiments.

1. **Q: What is edge computing?**  
   **A:** Processing near data sources to reduce latency and bandwidth. It complements cloud compute rather than replacing it.

2. **Q: What is a digital twin?**  
   **A:** A continuously synchronized virtual model of a physical system. Accuracy and update frequency determine its usefulness.

3. **Q: What is spatial computing?**  
   **A:** Computing that understands and interacts with 3D space and physical context. AR/VR and robotics are common examples.

4. **Q: What is bioinformatics?**  
   **A:** Applying computation to biological data such as DNA and protein sequences. It requires scalable storage and careful reproducibility.

5. **Q: What is federated learning?**  
   **A:** Training a shared model without centralizing raw device data. Clients send updates, but privacy, communication, and poisoning risks remain.

6. **Q: What is a foundation model?**  
   **A:** A broadly trained model that can be adapted to multiple tasks. It creates reuse benefits but may carry bias and high compute costs.

7. **Q: What is a research hypothesis?**  
   **A:** A testable prediction about a relationship or effect. It should define variables, expected outcome, and falsification criteria.

8. **Q: What is reproducibility?**  
   **A:** The ability to recreate results using the same data, code, environment, and parameters. Versioning and experiment tracking support it.

9. **Q: What is a benchmark?**  
   **A:** A standardized task or workload used to compare systems. Benchmarks can be misleading when they do not match real usage.

10. **Q: How do you evaluate emerging technology?**  
    **A:** Define the problem, test against a baseline, measure user/business outcomes, assess maturity, security, cost, and reversibility.

```text
Experiment:
Hypothesis -> baseline -> controlled change -> metric
-> confidence interval -> decision -> document
```

---

## 25. Healthcare

**Platform lens:** wearable health telemetry, patient records, medical imaging, prescriptions, and privacy-preserving analytics.

1. **Q: What is an electronic health record (EHR)?**  
   **A:** A digital record of patient care, including diagnoses, medications, labs, and visits. It requires interoperability, auditability, and strict access control.

2. **Q: What is interoperability?**  
   **A:** The ability for systems to exchange and use data. Standards such as FHIR define structures and APIs.

3. **Q: What is a medical image?**  
   **A:** A diagnostic image such as X-ray, CT, MRI, or ultrasound. Imaging pipelines require large storage, DICOM handling, and secure viewing.

4. **Q: What is HIPAA?**  
   **A:** A US regulation governing protected health information. It requires appropriate safeguards, access controls, and documented processes.

5. **Q: What is de-identification?**  
   **A:** Removing or transforming identifiers so data cannot reasonably identify an individual. Re-identification risk should still be assessed.

6. **Q: What is a clinical decision support system?**  
   **A:** Software that provides recommendations to clinicians using rules or models. It must be explainable, monitored, and supervised.

7. **Q: What is an audit log in healthcare?**  
   **A:** A tamper-resistant record of who accessed or changed health data. It supports investigations and compliance.

8. **Q: What is a wearable health signal?**  
   **A:** A physiological or activity measurement from a wearable. It needs calibration, missing-data handling, and context to avoid overclaiming.

9. **Q: What is a false positive in screening?**  
   **A:** A result that indicates a condition when it is absent. False positives can cause anxiety and unnecessary procedures.

10. **Q: What is a healthcare AI safety requirement?**  
    **A:** Validate on representative populations, monitor drift, provide uncertainty, preserve clinician oversight, and maintain rollback and incident plans.

```text
Wearable -> device validation -> consent -> encrypted sync
-> secure health store -> clinician review -> audit log
```

---

## 26. Banking and Finance

**Platform lens:** Amazon payments, YouTube monetization, GitHub billing, Google Maps ads billing, Netflix subscriptions, wearable payment devices.

1. **Q: What is a transaction?**  
   **A:** A recorded financial operation that changes account balances or obligations. It requires atomicity, auditability, and reconciliation.

2. **Q: What is double-entry bookkeeping?**  
   **A:** Every transaction records equal debits and credits across accounts. It helps detect balance errors.

3. **Q: What is ACID in banking?**  
   **A:** Atomicity prevents partial transfers, consistency preserves rules, isolation prevents conflicts, and durability protects committed records.

4. **Q: What is idempotency in payments?**  
   **A:** Retrying a payment with the same key does not charge twice. It is essential for network retries and client timeouts.

5. **Q: What is fraud detection?**  
   **A:** Identifying suspicious transactions using rules, behavioral features, and ML. Decisions must balance fraud loss, false declines, and explainability.

6. **Q: What is a credit score?**  
   **A:** A model-derived estimate of credit risk. It should be governed for fairness, data quality, explainability, and regulatory compliance.

7. **Q: What is KYC/AML?**  
   **A:** Know Your Customer verifies identity; Anti-Money Laundering detects and reports suspicious activity. Both require audit trails and risk-based controls.

8. **Q: What is reconciliation?**  
   **A:** Comparing records across systems to detect differences. Daily reconciliation is common for payments and ledgers.

9. **Q: What is a ledger?**  
   **A:** An append-only record of financial entries. It supports audit, correction, and reporting; corrections are usually new entries, not overwrites.

10. **Q: What is a payment’s consistency boundary?**  
    **A:** The components that must update atomically or through a reliable saga. Payment, order, inventory, and notification effects often require separate compensation.

```sql
-- Append-only ledger entries
INSERT INTO ledger_entries (transaction_id, account_id, debit, credit)
VALUES ('tx_001', 'cash', 100.00, 0),
       ('tx_001', 'revenue', 0, 100.00);

SELECT transaction_id
FROM ledger_entries
GROUP BY transaction_id
HAVING SUM(debit) <> SUM(credit);
```

---

## Reference Links

Use official documentation and standards when preparing detailed answers.

| Topic | Reference |
|---|---|
| HTML/CSS/JavaScript | [MDN Web Docs](https://developer.mozilla.org/) |
| Web APIs | [WHATWG HTML](https://html.spec.whatwg.org/) |
| HTTP and URL standards | [IETF RFC Editor](https://www.rfc-editor.org/) |
| Git | [Git Documentation](https://git-scm.com/doc) |
| GitHub Actions | [GitHub Actions Docs](https://docs.github.com/en/actions) |
| Docker | [Docker Documentation](https://docs.docker.com/) |
| Kubernetes | [Kubernetes Documentation](https://kubernetes.io/docs/) |
| Terraform | [Terraform Documentation](https://developer.hashicorp.com/terraform/docs) |
| AWS | [AWS Documentation](https://docs.aws.amazon.com/) |
| Azure | [Microsoft Azure Documentation](https://learn.microsoft.com/azure/) |
| Google Cloud | [Google Cloud Documentation](https://cloud.google.com/docs) |
| SQL | [PostgreSQL Documentation](https://www.postgresql.org/docs/) |
| Redis | [Redis Documentation](https://redis.io/docs/) |
| Apache Kafka | [Kafka Documentation](https://kafka.apache.org/documentation/) |
| Apache Flink | [Flink Documentation](https://flink.apache.org/docs/) |
| Prometheus | [Prometheus Documentation](https://prometheus.io/docs/) |
| Grafana | [Grafana Documentation](https://grafana.com/docs/) |
| OpenTelemetry | [OpenTelemetry Documentation](https://opentelemetry.io/docs/) |
| OWASP | [OWASP Foundation](https://owasp.org/) |
| NIST Cybersecurity | [NIST CSF](https://www.nist.gov/cyberframework) |
| FHIR | [FHIR Standard](https://hl7.org/fhir/) |
| HIPAA | [HHS HIPAA Information](https://www.hhs.gov/hipaa/) |
| PCI DSS | [PCI Security Standards](https://www.pcisecuritystandards.org/) |
| Web3/Solidity | [Solidity Documentation](https://docs.soliditylang.org/) |
| Quantum computing | [IBM Quantum Learning](https://learning.quantum.ibm.com/) |
| ML | [scikit-learn Documentation](https://scikit-learn.org/stable/) |

---

**Everything connects through data:** data is created, transmitted, transformed, stored, secured, analyzed, and converted into value.
