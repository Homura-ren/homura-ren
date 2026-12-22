<div align="center">

  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=89b4fa&amp;height=200&amp;section=header&amp;text=Hi,%20I%20am%20Homura%20%E7%82%8E&amp;fontSize=50&amp;animation=fadeIn&amp;fontAlignY=38&amp;desc=Backend%20Engineer%20%7C%20AWS%20%26amp%3B%20Cloud%20Infrastructure&amp;descAlignY=55&amp;descAlign=50&amp;v=2026" alt="Profile Header" />

  <p><em>Building fault-tolerant, scalable backend systems and cloud infrastructure with Python, FastAPI, and Terraform.</em></p>
  
  <a href="https://linkedin.com/in/mohankira07"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:mohankira07@protonmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&amp;logo=protonmail&amp;logoColor=white" alt="Email"/></a>
  <a href="https://mohankiran.carrd.co/"><img src="https://img.shields.io/badge/Portfolio-89b4fa?style=for-the-badge&amp;logo=carrd&amp;logoColor=white" alt="Portfolio"/></a>

</div>

---

### 🧑‍💻 About Me
I am a Backend Engineer specializing in building fault-tolerant, scalable backend systems and cloud infrastructure. I design Multi-AZ AWS architectures, build async API services with FastAPI (idempotency, concurrency control), and automate CI/CD pipelines. My goal is to build robust, production-grade systems using Infrastructure as Code (Terraform) and containerized workflows.

---

### 🛠️ Key Skills Matrix

| Category | Technologies |
| --- | --- |
| **Backend &amp; API** | ![FastAPI](https://img.shields.io/badge/FastAPI-0D1117?style=for-the-badge&logo=fastapi&logoColor=009688) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy_2.0-0D1117?style=for-the-badge&logo=python&logoColor=D7191C) ![Alembic](https://img.shields.io/badge/Alembic-0D1117?style=for-the-badge&logo=python&logoColor=D7191C) ![pytest](https://img.shields.io/badge/pytest-0D1117?style=for-the-badge&logo=pytest&logoColor=0A9EDC) |
| **Database** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0D1117?style=for-the-badge&logo=postgresql&logoColor=4169E1) ![MySQL](https://img.shields.io/badge/MySQL-0D1117?style=for-the-badge&logo=mysql&logoColor=4479A1) |
| **Tools &amp; DevOps** | ![Git](https://img.shields.io/badge/Git-0D1117?style=for-the-badge&logo=git&logoColor=F05032) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0D1117?style=for-the-badge&logo=githubactions&logoColor=2088FF) ![Docker](https://img.shields.io/badge/Docker-0D1117?style=for-the-badge&logo=docker&logoColor=2496ED) ![Docker Compose](https://img.shields.io/badge/Docker_Compose-0D1117?style=for-the-badge&logo=docker&logoColor=2496ED) ![Linux](https://img.shields.io/badge/Linux-0D1117?style=for-the-badge&logo=linux&logoColor=FCC624) |
| **Cloud &amp; Infrastructure** | ![AWS](https://img.shields.io/badge/AWS-0D1117?style=for-the-badge&logo=amazonwebservices&logoColor=FF9900) ![Terraform](https://img.shields.io/badge/Terraform-0D1117?style=for-the-badge&logo=terraform&logoColor=844FBA) ![LocalStack](https://img.shields.io/badge/LocalStack-0D1117?style=for-the-badge&logo=localstack&logoColor=00FFCC) |
| **Languages** | ![Golang](https://img.shields.io/badge/Go-0D1117?style=for-the-badge&logo=go&logoColor=00ADD8) ![Python](https://img.shields.io/badge/Python-0D1117?style=for-the-badge&logo=python&logoColor=3776AB) ![C](https://img.shields.io/badge/C-0D1117?style=for-the-badge&logo=c&logoColor=A8B9CC) ![Lua](https://img.shields.io/badge/Lua-0D1117?style=for-the-badge&logo=lua&logoColor=2C2D72) ![Bash](https://img.shields.io/badge/Bash-0D1117?style=for-the-badge&logo=gnu-bash&logoColor=4EAA25) ![Java](https://img.shields.io/badge/Java-0D1117?style=for-the-badge&logo=openjdk&logoColor=ED8B00) |

---

### 🚀 Featured Projects

#### 🛡️ [RankGuard – Async Transaction Processor &amp; Leaderboard](https://github.com/homura-ren/RankGuard)
> **Tech Stack:** `Python`, `FastAPI`, `PostgreSQL`, `SQLAlchemy 2.0`, `Alembic`, `Docker Compose`, `pytest`

*   Prevented double-spending under concurrent requests by implementing idempotency keys and row-level PostgreSQL locking (`SELECT FOR UPDATE`) in an async FastAPI service.
*   Enabled multi-factor scoring (earn, spend, bonus) by implementing materialized rank computation with atomic SQLAlchemy snapshot updates.
*   Automated schema migrations with Alembic across Docker Compose environments and built an integration test suite verifying race-condition safety and rollback behavior.

#### 🧹 [AWS Cost Hygiene &amp; FinOps Automation](https://github.com/homura-ren/Multi-Cloud-Cost-Hygiene-Automation)
> **Tech Stack:** `LocalStack`, `Terraform`, `Python`, `GitHub Actions`, `AWS (EC2, EBS, S3, VPC)`

*   Enabled zero-cost local infrastructure testing by emulating EC2, EBS, S3, and VPC workflows with LocalStack and Terraform prior to AWS deployment.
*   Reduced risk of orphaned cloud resources by building a Python janitor CLI that detects idle assets (unattached EBS, stopped EC2, unassociated EIPs) with dry-run safety and Protected-tag skip.
*   Automated `terraform fmt`, `validate`, `tflint`, and dry-run janitor audits in GitHub Actions, blocking misconfigured or untagged resource changes before merge.

#### 🌐 [AWS Scalable Web Architecture (Vocal4Local Migration)](https://github.com/homura-ren/AWS-Scalable-Web-Architecture)
> **Tech Stack:** `AWS (Route 53, CloudFront, ALB, ASG, RDS Multi-AZ)`, `Terraform`, `SOPS`

*   Re-architected a monolithic web app into a fault-tolerant 3-tier AWS environment using Terraform, deploying Auto Scaling Groups and Multi-AZ RDS across 2 Availability Zones.
*   Isolated application and database tiers across private subnets behind AWS WAF, achieving defense-in-depth network segmentation.
*   Offloaded static asset delivery to CloudFront with origin access controls and encrypted secrets management via SOPS, reducing origin compute load and securing IaC state.

---

### 📊 Data Analysis &amp; Visualization

#### 📈 [IPL Cricket Data Analytics &amp; Visualization](https://github.com/homura-ren/IPL_Analysis)
> **Tech Stack:** `Python (Pandas, NumPy)`, `Jupyter Notebook`, `Power BI`, `Matplotlib`, `Seaborn`

*   Performed exploratory data analysis on IPL matches and deliveries datasets using Pandas and NumPy across 6+ visualization dimensions including team performance, player statistics, and venue trends.
*   Built interactive Power BI dashboards for season distributions, top performers, match outcome patterns, and toss impact analysis.
*   Used Jupyter Notebook for iterative analysis, data cleaning, and statistical modeling with visualizations using Matplotlib and Seaborn.

---

### 🎓 Education
**B.Tech in Computer Science and Engineering**  
SRKR Engineering College, Andhra Pradesh, India (2023–2027, Expected May 2027)  
**CGPA:** 8.5/10 | Open to Relocation

---

### 📜 Certifications
*   [NPTEL CyberSecurity](https://nptel.ac.in/noc/E_Certificate/NPTEL25CS120S65310101810650629) — NPTEL
*   [NPTEL Software Testing](https://nptel.ac.in/noc/E_Certificate/NPTEL25CS113S25310089010650629) — NPTEL
*   [Credly Profile](https://www.credly.com/users/mohankiran07) — Credly
*   [AI-Powered Cloud Engineer](https://certificate.eduskillsfoundation.org/verify/4d6c9ddc4847b75c885f/4d6c9ddc4847b75c885f) — EduSkills Foundation
*   [AWS Cloud Fundamentals](https://aictecert.eduskillsfoundation.org/pages/home/verify.php?cert=506c51bebf5346e89556de98be1e44ce) — EduSkills Foundation
*   [Google AIML](https://aictecert.eduskillsfoundation.org/pages/home/verify.php?cert=62155c4f9c28fdb50f81b35d7f1dfe3a) — EduSkills Foundation
*   [HackerRank SQL (Advanced)](https://www.hackerrank.com/certificates/e0bfd3d447c0) — HackerRank
*   [EdX Data Analysis](https://courses.edx.org/certificates/58ec6b0d856f4649952df63980273ecd) — EdX
*   [EdX PowerBI](https://courses.edx.org/certificates/660fdd73a16a4cb5bade011d40915ae1) — EdX
*   [Google Project Management](https://coursera.org/verify/6D9HTS2HRFHG) — Coursera

---

### 🏆 Achievements
*   **TCS Digital Systems Engineer Offer** — Secured through competitive on-campus recruitment (Top-tier package).
*   **NPTEL Gold Medalist — Cyber Security** — Awarded Elite + Gold Medal certification by NPTEL/IIT in Cyber Security (Top Percentile).

---

### ⚡ Dynamic Metrics &amp; Activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=homura-ren&amp;layout=pie&amp;langs_count=8&amp;theme=catppuccin_mocha&amp;bg_color=00000000&amp;hide_border=true" alt="Top Languages" />
</p>
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=homura-ren&amp;show_icons=true&amp;hide_rank=true&amp;theme=catppuccin_mocha&amp;bg_color=00000000&amp;hide_border=true" alt="GitHub Stats" width="48%" />
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=homura-ren&amp;theme=catppuccin_mocha&amp;background=00000000&amp;hide_border=true" alt="GitHub Streak" width="48%" />
</p>

---

### 🤝 Get In Touch
*   **Open to:** Backend API design collaborations, cloud infrastructure projects, and internship opportunities.
*   **LinkedIn:** [linkedin.com/in/mohankira07](https://linkedin.com/in/mohankira07)
*   **Email:** [mohankira07@protonmail.com](mailto:mohankira07@protonmail.com)
*   **Signal:** [Homura.07](https://signal.me/#eu/YDhg0MDChhlGF3I2-MMTdWZKxD5RHDIOI4kUkamW1bSkGs3tI5tCYKWtVEv4rj01)
*   **HackerRank:** [hackerrank.com/profile/SoulByte07](https://www.hackerrank.com/profile/SoulByte07)
