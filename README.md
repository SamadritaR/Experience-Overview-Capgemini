# Experience Overview : Capgemini
#  Capgemini Experience: Senior Analyst | DevOps Engineer (Senior Software Engineer) 

Between September 2021 and June 2024, I worked as a **Senior Analyst** at Capgemini Technology Services across two major workstreams:

- **Jira (Atlassian):** Salesforce automation, workflow design, and sprint analytics for a large multi-team program.
- **Mercedes-Benz Global Ordering Platform:** API integrations across GitLab, Jira and Confluence, reliability & platform operations with ML-assisted detection, and infrastructure automation.

My role combined **DevOps automation**, **machine learning integration**, and **large-scale system optimization** for Mercedes-Benz, alongside **business analysis**, **data analysis**, and **product execution** on the Jira stack.

This page covers what I actually shipped—problems solved, how I built the solutions, the tools I used—and the measurable outcomes.

---
## PROJECT I : Jira (Atlassian) [December 2021 - November 2022]
**Salesforce Automation, Workflow Design & Sprint Analytics**

## 1. Salesforce to Jira Ticket Automation (Apex Trigger + Jira REST API + Webhooks)

**Context:**  
Every support case that came into Salesforce had to be copied into Jira by hand and assigned to a team. It was slow, and cases often landed with the wrong team.

**How I did it:**

1. **Wrote an Apex trigger on the Salesforce Case object** that fired whenever a new support case was created.
2. **Made the callout asynchronously:** Salesforce does not allow HTTP callouts directly inside a trigger, so the trigger handed the case to an asynchronous Apex method that called the Jira REST API.
3. **Mapped Salesforce fields to Jira fields:** subject, description, priority and product became the new Jira issue.
4. **Routed each ticket automatically:** the case type and product decided the Jira project and component, so the ticket landed straight in the right team's queue.
5. **Saved the Jira issue key back on the Salesforce case**, so support agents could see which ticket was tracking their case.
6. **Synced status back with a Jira webhook:** when the Jira ticket changed status, the webhook updated the Salesforce case, so agents knew when an issue was resolved without leaving Salesforce.

**Result:**  
Removed manual ticket entry for the support team and stopped cases from being sent to the wrong team.

---

## 2. Workflow Design and Backlog Management

- **Workflow ownership:** Consolidated and designed new workflows and reduced statuses **16 → 7**, simplifying ticket transitions. Standardized story/bug templates and **acceptance criteria** to cut thrash and clarify handoffs.
- **Jira configuration:** Configured and optimized Jira plugins for roadmap visualization, automation rules, dependency tracking, and custom reporting dashboards, and enabled release note publishing from merged tickets.
- **Backlog & documentation:** Groomed epics into right-sized stories, phased features across sprints, and documented process steps in Confluence using a **modular/compartmentalized** style; communicated changes to stakeholders.
- **Impact:** Reduced sprint overruns and improved delivery predictability across **5 teams (120+ engineers & executives)**.

## PROJECT II : Mercedes-Benz Global Ordering Platform [December 2022 - June 2024]

## 1. API Integrations Across GitLab, Jira and Confluence (Webhooks + Jira REST API + Jira Automation)

**Context:**  
Code changes lived in GitLab, tickets lived in Jira and documentation lived in Confluence, and none of them talked to each other. Nobody could easily see what had actually shipped for a ticket, and fixes were often closed with no write up, so the same issues got solved again from scratch.

**How I did it:**

1. **Set a linking convention:** every commit message and merge request title carried its Jira ticket key (for example `GO-1234`), so each code change could be matched to its ticket automatically.
2. **Configured GitLab webhooks** on push and merge request events, so GitLab sent an event payload every time code was pushed or a merge request was opened or merged.
3. **Called the Jira REST API** from the webhook handler: it read the ticket key from the payload and posted the commit, author, branch and merge request link onto that Jira ticket, and moved the ticket forward when the merge request was merged.
4. **Added a Jira automation rule** on the workflow so a ticket could not move to Done until a Confluence knowledge base page was linked to it.
5. **Standardized the Confluence page template:** what broke, how it was solved, and how to handle similar issues next time. These pages became the runbooks other engineers used.

**Result:**  
Raised delivery visibility by 70%, since every ticket showed exactly what code shipped for it, and built a searchable knowledge base of runbooks for the team.

---

## 2. Infrastructure Automation for a 75 VM Fleet on AWS (Groovy + Python + GitLab CI/CD + Cron)

**Context:**  
Manual weekly reboots for our 75 VM fleet on AWS (both Linux and Windows) were disrupting workflows and wasting ops time. We needed a safe, repeatable way to automate reboots without risking service downtime.

**How I did it:**

1. **Wrote Groovy and Python scripts** that stopped services in the right order, checked reboot conditions, and ran fallback safety checks before any VM restarted.
2. **Scheduled the scripts with cron jobs** using time zone specific triggers, so reboots across regions never overlapped and each environment rebooted in its own quiet window.
3. **Ran everything through GitLab CI/CD pipelines**, giving the team one central place to trigger, track and roll back the automation.
4. **Verified every reboot** with post reboot health checks and logs, so a VM that came back unhealthy was caught right away.

**Result:**  
Cut manual overhead by 85% and reduced missed reboots across environments.

---

## 3. Databricks Pipelines and Platform Metrics (Databricks + Prometheus Pushgateway + Grafana)

**Context:**  
Platform data the team needed for health checks and release decisions sat in Databricks, separate from our Prometheus and Grafana monitoring. There was no single view of platform health during release calls.

**How I did it:**

1. **Built Databricks notebooks** in Python and SQL that cleaned and aggregated platform data into tables.
2. **Scheduled the notebooks as Databricks jobs**, so the pipelines ran on their own without anyone kicking them off.
3. **Pushed key metrics to the Prometheus Pushgateway** at the end of each job. Prometheus normally pulls metrics from running services, but a scheduled job finishes before Prometheus can scrape it, so the job pushed its numbers to the Pushgateway and Prometheus scraped them from there.
4. **Connected Grafana to Databricks** through Grafana's Databricks data source, so dashboards could query Databricks tables directly with SQL.
5. **Built release dashboards** in Grafana that combined Prometheus metrics with Databricks data, giving the team one view of platform health during release calls.

**Result:**  
Cut mean time to detect (MTTD) by 40% and gave release calls a single, trusted view of platform health.

---

## 4. VM Configuration & Platform Support for Global Ordering (Ansible + Docker)

**Context:**  
The Global Ordering (GO) platform relied on a large fleet of virtual machines supporting critical services. Inconsistent VM configuration and environment-specific setup issues were impacting platform stability and increasing operational overhead during deployments and incident response.

**How I did it:**  
- Used **Ansible** to standardize configuration across GO platform virtual machines, including service initialization, dependency management, environment variables, and access controls.  
- Maintained **Ansible playbooks** to support repeatable VM setup during platform updates, node replacements, and recovery scenarios, ensuring parity between production and non-production environments.  
- Supported **Docker-based services** running on GO platform VMs by validating container runtime configuration, host-level dependencies, and resource settings required for stable operation.  
- Worked closely with GO platform application teams to troubleshoot VM- and container-related issues, isolating failures caused by configuration drift, dependency mismatches, or host-level constraints.

**Result:**  
Improved configuration consistency across GO platform VMs, reduced environment-specific issues during deployments and recovery events, and increased overall platform stability for customer-facing services.

---

## 5. Predictive Resource Management (EDA + XGBoost + TensorFlow)

**Context:**  
Our team was facing unpredictable spikes in CPU/memory/disk usage. I built a forecasting system to help autoscale the infrastructure **before** performance bottlenecks hit.

**How I did it:**

- Used **Exploratory Data Analysis (EDA)** on telemetry logs to identify meaningful signals (e.g., CPU load cycles, I/O wait patterns).
- Engineered time-series features and fed them into a **TensorFlow/XGBoost model pipeline**.
- Tuned hyperparameters using grid search, evaluated with MAPE + RMSE.
- Integrated this into a staging environment to simulate predictions on real usage data.
- Connected forecasts to **auto-scaling policies** via config-driven alerts.

**Result:**  
Improved auto-scaling response time by 35% and reduced alert fatigue for the infrastructure team.

---

## 6. Real-Time Anomaly Detection (PyTorch + DBSCAN + KMeans)

**Context:**  
During VM domain migrations (Windows/Linux), unexpected errors would disrupt services. There was no proactive signal for these failures.

**How I did it:**

- Extracted **log features** using Python + regex (patterns, error codes, frequencies).
- Used **unsupervised learning** (DBSCAN + KMeans with PyTorch) to group normal patterns and highlight outliers.
- Deployed these models using Docker containers and integrated them into the pipeline for scheduled batch inference.
- Set thresholds dynamically to adjust for workload volume (avoiding too many false positives).

**Result:**  
 Detected migration issues 60% faster, reducing system downtime by 40%.

---

## 7. Monitoring & Observability Stack (Docker Compose + Prometheus + Grafana + ELK)

**Context:**  
There were too many siloed dashboards — we needed a unified, real-time view of system health, migration logs, and application latency.

**How I did it:**

- Deployed **Prometheus + Grafana stacks** via **Docker Compose**, with job-specific exporters (node, VM, infra, app layer).
- Built custom dashboards to visualize CPU/mem trends, network spikes, and alert conditions.
- Integrated **ELK Stack (Elasticsearch, Logstash, Kibana)** for full-text log search and live filtering of errors.
- Used **Portainer** to manage containers visually during rapid debugging and testing.

**Result:**  
Reduced root cause analysis time by 70%, improved alerting coverage across distributed systems.

---
## 8. Container Monitoring & System Observability (cAdvisor + Node Exporter + ELK)

**Context:**  
We were running containerized applications across multiple VMs, but didn’t have a clean, unified view into CPU/memory usage, disk I/O, or container-level resource bottlenecks.  
Our team needed a way to monitor container health, performance trends, and flag spikes **before** they became service issues.

---

###  How I Did It

1. **Setup cAdvisor on each container host**
   - Used Docker to deploy cAdvisor containers across all VM instances.
   - Exposed metrics at port `:8080` and mounted Docker socket for access to live container stats.
   - Metrics included: CPU usage, memory limit vs consumption, I/O stats, and container uptime.

2. **Integrated with Prometheus**
   - Added `cAdvisor` as a scrape target in Prometheus configuration.
   - Defined scrape intervals based on container volatility and load conditions.
   - Used `prometheus.yml` config to group container metrics by VM region and environment tag (e.g., staging, prod).

3. **Visualized in Grafana**
   - Created Grafana dashboards to monitor:
     - Top resource-consuming containers
     - CPU throttling
     - Memory spikes vs limits
     - Container restart trends
   - Added annotations from deployment logs to correlate code pushes with performance issues.

4. **Extended logging with ELK Stack**
   - Used **Logstash** to collect container logs and push them to **Elasticsearch**.
   - Set up dashboards in **Kibana** for full-text search and filtering by container ID, image, or log level.
   - Combined this with system logs to give full observability across container + VM.

5. **Used Node Exporter for host-level metrics**
   - Monitored host metrics (CPU, disk I/O, swap, file descriptors) via Node Exporter.
   - Overlaid these on Grafana dashboards to correlate system-level and container-level behavior.

---

###  Outcome

- Enabled live observability across 100+ containers  
- Improved debugging efficiency during on-call rotations by **>60%**  
-  Helped DevOps proactively manage workloads and spot memory leaks or crash loops early  
-  Supported transition to GitOps by making container health part of the CI/CD health checks

---

Tools Used:
- `cAdvisor` for per-container resource monitoring  
- `Prometheus` + `Node Exporter` for system metrics  
- `Grafana` for visual dashboards  

## 9. Data Engineering & Log Processing (Hadoop + AWS S3 + Hive + SQL)

**Context:**  
We had terabytes of logs across VM environments — impossible to process with standard tools. I helped build a scalable pipeline for log analytics.

**How I did it:**

- Ingested logs from **AWS S3**, parsed using Python scripts with regular expressions and stored structured outputs.
- Ran processing jobs using **Hadoop MapReduce** and queried summaries via **Hive**.
- Used **PostgreSQL/MSSQL/Snowflake** to store aggregated metrics for later BI consumption.

**Result:**  
 Reduced log processing time by 60%, enabled ML pipelines to pull directly from structured summaries.

---

## 10. Sprint Analytics + Jira Automation (SQL + Power BI + API Scripting)

**Context:**  
PMs wanted visibility into sprint health and backlog severity, but data was scattered across Jira, GitLab, and Slack.

**How I did it:**

- Built SQL pipelines to query Jira API data for issue type, cycle time, and velocity metrics.
- Developed **Power BI dashboards** for sprint tracking and stakeholder reporting.
- Automated updates via **Python-based API triggers** — syncing Confluence, Slack, and GitLab updates in real time.

**Result:**  
Reduced backlog review time and helped product managers reduce sprint overruns by 25%.

---

Alongside these , I have also :

- Simplified Jira Workflows
- Created Project Customizations
- Worked on Numerous Docker Compose Files
- Worked on various Infrastructure enhancement tasks 



---
Connect with me on [LinkedIn](https://www.linkedin.com/in/samadrita-roy-chowdhury)  
Back to Main Portfolio: [GitHub Profile](https://github.com/SamadritaR)
