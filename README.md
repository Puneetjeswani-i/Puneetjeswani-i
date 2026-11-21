<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=210&section=header&text=Puneet%20Jeswani&fontSize=54&fontColor=ffffff&fontAlignY=36&desc=Backend%20%26%20AI%20Engineer%20%E2%80%A2%20Payments%20%E2%80%A2%20Fraud%20Detection&descSize=18&descAlignY=58" alt="Puneet Jeswani, Backend & AI Engineer" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=2EA44F&center=true&vCenter=true&width=640&lines=Event-driven+payment+systems+with+Spring+Boot+%26+Kafka;Explainable+ML+%2B+local+LLMs+for+banking+fraud;B.Tech+CSE+%40+LNMIIT+Jaipur%2C+graduating+2027" alt="Event-driven payment systems with Spring Boot and Kafka. Explainable ML and local LLMs for banking fraud."/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/puneet-jeswani-b17551151"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:puneet.jeswani17@gmail.com"><img src="https://img.shields.io/badge/Email-Get_in_touch-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://puneetjeswani-i.github.io/Razorpay-microservices/#/demo"><img src="https://img.shields.io/badge/Live_Demo-Payment_Gateway-2EA44F?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live demo of the payment gateway"/></a>
</p>

<p align="center">
  💼 <b>Open to Backend / AI Engineer roles in fintech &amp; security</b><br/>
  B.Tech CSE, LNMIIT Jaipur · graduating 2027
</p>

---

## 👨‍💻 About me

I build backend systems where getting it right matters: **payment gateways** that must never charge twice, and **fraud-detection pipelines** that must explain every verdict.

- 🏦 **Payments:** event-driven Spring Boot microservices, Kafka with the transactional outbox, idempotent APIs, an encrypted card vault, signed webhooks and settlements
- 🛡️ **Fraud & security:** Android banking-malware analysis (Androguard, YARA, MITRE ATT&CK), XGBoost + SHAP mule-account scoring, and a fully local RAG pipeline on Mistral-7B
- 🏆 **Finalist, Bank of India Hackathon:** top 25 teams nationwide, finals at IIT Hyderabad
- 💼 **Web Developer Intern, Rambhiya Infotech** (May – Jul 2026): shipped a responsive multi-page client site with bookings and an admin dashboard
- 🎓 **B.Tech in Computer Science & Engineering, LNMIIT Jaipur** (2023 – 2027) · JEE Main 97.5 percentile
- 🎤 **Sponsorship Head, Plinth** (LNMIIT's annual tech fest): ₹30 lakh+ budget, 10,000+ attendees
- 📍 Kota, Rajasthan, India

---

## 🚀 Featured projects

### 💳 [Distributed Payment Gateway](https://github.com/Puneetjeswani-i/Razorpay-microservices) · [▶ Live demo](https://puneetjeswani-i.github.io/Razorpay-microservices/#/demo)

A Razorpay-style payment gateway built as Spring Boot microservices with Spring Cloud, Kafka, Redis and PostgreSQL.

- **Architecture:** an API gateway with JWT and API-key auth in front of merchant, payment, vault and operations services, plus Eureka discovery and Git-backed Spring Cloud Config
- **Payments:** Card, UPI and Net Banking through strategy and adapter patterns, guarded by a payment state machine with a full transition log
- **Reliability:** transactional outbox to Kafka, Redis idempotency keys, Resilience4j circuit breakers on OpenFeign calls, and three rate limiters (fixed window, sliding window in Lua, token bucket)
- **Security:** an AES-encrypted card vault, so raw card data is never stored
- **Operations:** HMAC-SHA256-signed webhooks with 7-attempt exponential backoff and a dead-letter queue, plus scheduled per-merchant settlements
- **Ops tooling:** Zipkin, Prometheus and Grafana; Kubernetes (kind) with Kustomize; a JMeter load test; a merchant dashboard deployed to GitHub Pages

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/Spring_Cloud-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring Cloud"/>
  <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Apache Kafka"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes"/>
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana"/>
</p>

### 🛡️ [SetuGuard: Banking Fraud Detection](https://github.com/Puneetjeswani-i/SetuGuard) · 🏆 BOI Hackathon finalist

Links Android banking malware to the mule bank accounts behind it, in one Flask API and dashboard. Team project (Ciphered Four); I owned the Flask bridge, the audit-trail dashboard and the matcher logic.

- **APK evidence extraction:** Androguard static analysis, MITRE ATT&CK for Mobile mapping through FAISS retrieval, and generated YARA rules behind a validation gate
- **Mule-account scoring:** XGBoost with SHAP explanations, reaching **AUROC 0.872** and **25× lift in the top 1%** of accounts (median of 20 holdouts)
- **Bridge:** joins a malicious APK to flagged accounts through its publisher-certificate SHA-256 and C2 host
- **Local RAG that never decides:** Mistral-7B via Ollama writes the analyst narrative with schema-constrained citations, while the verdict always comes from deterministic rules, so results stay the same with the LLM offline

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask"/>
  <img src="https://img.shields.io/badge/XGBoost-189FDD?style=flat-square" alt="XGBoost"/>
  <img src="https://img.shields.io/badge/SHAP-FF0D57?style=flat-square" alt="SHAP"/>
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white" alt="FAISS"/>
  <img src="https://img.shields.io/badge/Ollama-Mistral--7B-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama with Mistral-7B"/>
  <img src="https://img.shields.io/badge/YARA-B22222?style=flat-square" alt="YARA"/>
  <img src="https://img.shields.io/badge/MITRE_ATT%26CK-C8102E?style=flat-square" alt="MITRE ATT&CK"/>
</p>

### 🧱 [Payment Gateway: Monolith](https://github.com/Puneetjeswani-i/Razorpay-monolith)

The same gateway as one modular Spring Boot application, with orders, payments, the card vault, webhooks and settlements in a single codebase. Read it next to the microservices version to compare the two designs.

---

## 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,python,flask,fastapi,js,ts,nodejs,express,react,html,css,postgres,mysql,mongodb,redis,kafka,docker,kubernetes,aws,prometheus,grafana,maven,git,githubactions,sklearn&perline=13" alt="Java, Spring, Python, Flask, FastAPI, JavaScript, TypeScript, Node.js, Express, React, HTML, CSS, PostgreSQL, MySQL, MongoDB, Redis, Kafka, Docker, Kubernetes, AWS, Prometheus, Grafana, Maven, Git, GitHub Actions, scikit-learn"/>
</p>

| Area | Skills |
|---|---|
| **Languages** | Java · Python · JavaScript · TypeScript · SQL · C |
| **Backend** | Spring Boot · WebFlux · Spring Security · Spring Data JPA · Hibernate · Spring Cloud (Gateway, Eureka, Config, OpenFeign) · Node.js · Express · Flask · FastAPI · REST · JWT · OAuth 2.0 |
| **Messaging & architecture** | Apache Kafka · event-driven design · SAGA · transactional outbox · Resilience4j |
| **Databases** | PostgreSQL · MySQL · MongoDB · Redis · Flyway |
| **AI / ML** | RAG · LLMs (Mistral-7B via Ollama) · FAISS · embeddings · schema-constrained output · XGBoost · SHAP |
| **Security** | AES-256 · HMAC-SHA256 · Androguard · YARA · MITRE ATT&CK |
| **DevOps & testing** | Docker · Kubernetes · Prometheus · Grafana · Zipkin · JMeter · Maven · Git · CI/CD · AWS EC2 · JUnit 5 · Mockito · Testcontainers |
| **Frontend** | React · HTML5 · CSS3 |
| **Core CS** | Operating Systems · Computer Networks · Cryptography · Software Testing |

---

## 🤝 Let's connect

I'm looking for **Backend / AI Engineer** roles in **fintech and security**. If you're hiring, or want to talk payments, Kafka or fraud detection, I'd love to hear from you.

<p align="center">
  <a href="https://www.linkedin.com/in/puneet-jeswani-b17551151"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:puneet.jeswani17@gmail.com"><img src="https://img.shields.io/badge/Email-Get_in_touch-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=110&section=footer" alt="" width="100%"/>
</p>
