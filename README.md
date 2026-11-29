<div align="center">

# Syed Muneeb Ahmed

**BS Computer Science (Batch 2022) · FAST-NUCES**  
**Cloud Computing · DevOps & Containers · Cybersecurity & Networking · Applied ML & Computer Vision**

[GitHub](https://github.com/thegreatmuneebahmed) · [LinkedIn](https://www.linkedin.com/in/syed-muneeb-ahmed9176/)

</div>

---

## Profile

I am a final-year **BS Computer Science** student (Batch 2022) at **FAST-NUCES**, focused on software engineering, cloud infrastructure, DevOps orchestration, network/application security, and applied computer vision.

My technical work combines systems fundamentals with verifiable hands-on implementation: designing isolated multi-network container architectures, deploying and probing workloads on Kubernetes, provisioning cloud infrastructure with Terraform, and building geospatial deep-learning pipelines. Alongside systems coursework, **Solar Sensing** is my Final Year Project (FYP I & II) investigating urban rooftop solar adoption from multi-year satellite imagery.

I prioritize reproducible configurations, evidence-backed verification, and clear documentation of system constraints and limitations.

---

## Technical Focus

| Area | Hands-On Scope & Coursework Focus |
|---|---|
| **Cloud Computing & IaC** | AWS VPC architecture (public/private subnets, route tables, IGW, security groups, EC2 tiers), Terraform provisioning, and 3-tier deployment models |
| **DevOps & Container Orchestration** | Linux administration, Docker, multi-network Docker Compose, Kubernetes (`kubectl`, Minikube, Deployments, StatefulSets, DaemonSets, Jobs, Liveness/Readiness Probes) |
| **Cybersecurity & Networking** | Computer networks, subnetting and routing topologies, OSINT/reconnaissance (`Amass`), OpenSSL/PKI, phishing classification, and LLM prompt-leakage evaluation |
| **Applied ML & Computer Vision** | Geospatial satellite imagery curation (2021–2025), COCO/YOLO polygon annotation, Mask R-CNN, U-Net semantic segmentation, and YOLOv11-seg |
| **Software & Backend Engineering** | Python (Flask), Node.js/Express, React + TypeScript (Vite), C/C++ (OOP, OpenMP, MPI), MongoDB, Nginx |

These descriptions reflect concepts and tools used in completed university projects, laboratory work, and ongoing final-year research.

---

## Selected Projects & Engineering Work

### 1. Solar Sensing — Rooftop Solar Detection & Area-Wise Solarization Assessment (FYP I & II)

**Python · PyTorch · Mask R-CNN · U-Net · YOLOv11-seg · Flask · React/TypeScript · Geospatial KML/KMZ**

A two-semester Final Year Project assessing rooftop solar photovoltaic (PV) adoption across Hayatabad, Peshawar using multi-year satellite imagery and computer vision.

- **Dataset Construction:** Curated **1,275 high-resolution satellite image patches** across five annual snapshots (**2021–2025**) over Hayatabad AOI grid blocks, annotated in COCO and YOLO segmentation formats via Hugging Face and Roboflow.
- **Segmentation Pipeline:** Trained and compared **Mask R-CNN** (instance segmentation), **U-Net CNN** (pixel-wise semantic segmentation), and **YOLOv11-seg** across temporal test splits.
- **Telemetry & Solarization Mapping:** Aggregated segmented rooftop panel masks by spatial grid block and year to quantify installation growth and surface-area density from 2021 to 2025.
- **Verification Interface (`SolarSight UI`):** Built a **Flask** backend API and **React + TypeScript (Vite)** dashboard for side-by-side Mask R-CNN vs. U-Net inference overlays and multi-year adoption metrics.
- **Scope Note:** Historical multi-year growth (2021–2025) is measured from segmented patch data; predictive time-series forecasting beyond 2025 remains an active research workstream.

---

### 2. [Bootcamp Lab](https://github.com/thegreatmuneebahmed/bootcamp-lab)

**Linux · Docker · Docker Compose · Container Networking · Python**

A structured engineering log recording hands-on systems, containerization, and network verification exercises:

- Linux command-line workflows, process management, and permissions.
- Containerized Python HTTP services with Docker Compose and named-volume persistence.
- User-defined bridge networks, container DNS resolution, port publishing, and network isolation verified through live connectivity checks.

---

### 3. CampusNotes — Multi-Network Docker & Kubernetes Microservices Architecture

**Docker Compose · Kubernetes · Minikube · Node.js/Express · MongoDB · Nginx**

A multi-service web application (`frontend`, `admin`, `api`, `stats`, `mongo`) engineered to practice container network segmentation and Kubernetes orchestration:

- **Docker Multi-Network Isolation:** Segmented traffic across isolated bridge networks (`public_net`, `app_net`, `db_net`) so database containers remain unreachable from public-facing Nginx tiers.
- **Kubernetes Orchestration:** Migrated the multi-container stack to Kubernetes manifests utilizing Deployments, Services, ConfigMaps, Secrets, Headless Services, and StatefulSets on Minikube.

---

### 4. AWS Two-Tier VPC Infrastructure with Terraform & Security Research Labs

**Terraform · AWS (VPC, EC2, Subnets, Security Groups) · Python · PyTorch · OpenMP / MPI**

- **AWS Terraform Provisioning:** Authored declarative Terraform configurations (`main.tf`) provisioning a custom VPC (`10.0.0.0/16`), public and private subnets, Internet Gateway, route tables, and security-group-isolated Web and Application EC2 instances.
- **Information Security & LLM Leakage Evaluation:** Evaluated fine-tuned small language models (Tiny-GPT2) on synthetic credential datasets to measure memorization and prompt-extraction risks, alongside phishing detection and `SentinelAI` coursework prototypes.
- **Parallel & Distributed Computing:** Implemented shared-memory (**OpenMP**) and message-passing (**MPI**) parallel algorithms in C/C++.

---

## Verified Technical Stack

- **Systems & Infrastructure:** Linux (Ubuntu, WSL2), Docker, Docker Compose, Kubernetes (Minikube, `kubectl`), Terraform, AWS (VPC, EC2, IAM/SG fundamentals), Nginx
- **Languages:** Python, C, C++, JavaScript / TypeScript, SQL, Bash, PowerShell
- **Backend & Web:** Flask, Node.js, Express.js, React (Vite), REST APIs, MongoDB
- **Machine Learning & Vision:** PyTorch, Torchvision, OpenCV, Ultralytics YOLO, Scikit-Learn, NumPy, Matplotlib, Roboflow, Hugging Face
- **Parallel & Networking Tools:** OpenMP, MPI, Cisco Packet Tracer, Wireshark, OpenSSL, Amass, Git & GitHub

---

## Engineering Approach

1. **Ground Before Building:** Define problem constraints, inspect existing state, and establish clear scope boundaries.
2. **Isolate & Implement:** Build modular configurations with explicit network, permission, and dependency boundaries.
3. **Verify with Executed Evidence:** Validate behavior through reproducible tests, connectivity probes, and quantitative metrics.
4. **Document Honestly:** Record reproduction steps, architecture diagrams, and known limitations without exaggeration.

---

## Contact

- **GitHub:** [github.com/thegreatmuneebahmed](https://github.com/thegreatmuneebahmed)
- **LinkedIn:** [linkedin.com/in/syed-muneeb-ahmed9176](https://www.linkedin.com/in/syed-muneeb-ahmed9176/)

---

<sub>Focused on software engineering fundamentals, reproducible infrastructure, and evidence-backed technical work.</sub>
