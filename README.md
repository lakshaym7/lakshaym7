<div align="center">

# Hi, I'm Lakshay 👋

<a href="https://github.com/lakshaym7">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=1000&color=2F81F7&center=true&vCenter=true&width=650&lines=AI+Software+Engineer;LLM+Agents+%26+Full-Stack+AI+Products;Distributed+Systems+%26+Reliability;Best+Paper%2C+IEEE+ICDSBS+2025" alt="Typing SVG" />
</a>

<p>
MS Computer Science @ USC · AI Software Engineer · Los Angeles, CA
</p>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/lakshay-madan-gopal-4371aa21b)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:madangop@usc.edu)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/lakshaym7)

![Profile views](https://komarev.com/ghpvc/?username=lakshaym7&color=2F81F7&style=flat)

</div>

---

## About Me

I build AI products end to end, from the LLM agents and backend services underneath to the interfaces people actually work in. Most of my projects put a model in front of real decisions, such as insurance claims, safety alerts and production code, so I spend as much time on evaluation, testing and reliability as I do on the model itself.

🔭 Currently a **Software Engineer Intern at RJ Consulting Technologies**, finding where AI coding agents break real software, and finishing my MS at USC (May 2027).

🏆 **Best Paper Award**, IEEE ICDSBS 2025 · Published book chapter · Open-source contributor to **HippoRAG** and **Apache Cassandra**.

---

## Experience

### 🛠️ Software Engineer Intern, RJ Consulting Technologies &nbsp;`Sep 2026 to Present`
A client needed to know how reliably AI coding agents fix real bugs, so I tested 120+ agent runs across 22 task types in 14 Go and TypeScript repositories. I designed 34-criterion grading rubrics that the client adopted, with 24 re-grades varying by under 0.06, and built regression harnesses with Go race tests, Docker fault injection and Playwright that exposed 3 API startup regressions and 1 cross-organization data leak. Both evaluation deliverables were approved.

### 🧠 AI Engineer Intern, USC Institute for Creative Technologies &nbsp;`Nov 2025 to May 2026`
Working in a team of 3 to build AI opponents for a wargame, I developed decision-making agents that lifted task success by 10.2 points. I designed a multimodal Transformer in PyTorch that cut failures on ambiguous game states by 29%, then fine-tuned the agents with PPO and built an evaluation framework spanning 1,500+ episodes and 5 seeds, raising mean reward 24% and reaching the target in 27% fewer episodes.

### 💡 AI Student Intern, CodSoft &nbsp;`Jun 2024 to Jul 2024`
I inherited a parsing system that was quietly bleeding accuracy on user-facing responses, so I rebuilt it with automated validation and full test coverage and lifted response accuracy by 31%. From there I shipped REST API services that cut response latency by 22%, then profiled the backend end to end and trimmed pipeline execution time by 35%.

---

## Featured Projects

### 🏥 AI Agent Platform for Healthcare Claims Review
Insurance claim review is slow, and a wrong denial can cost a patient real money, so this system lets AI do the reading while people keep the final say. I built a Next.js/React and FastAPI workspace where RAG-grounded Llama agents retrieve payer policy, recommend and explain a decision, and route uncertain cases to human reviewers, reaching 85%+ recommendation acceptance and 90%+ escalation precision. I instrumented reviewer overrides and completion time and used the failure patterns to improve retrieval, tool schemas and agent behavior, raising task success from 85% to 90%+ and cutting median review time by 35%+ while keeping 100% top-1 policy retrieval. A conversational claim assistant answers questions with 90%+ grounded-answer correctness, 95%+ tool-call accuracy and under 5% unsupported responses, and the whole service runs on Amazon EKS with zero failed requests across rolling deploys and 15-second pod recovery.
<br>*Next.js · FastAPI · Llama 3.1 · vLLM · RAG · Multi-Agent Systems · AWS EKS* · [Repo](https://github.com/lakshaym7/healthcare-claims-ai-pipeline)

### 🗺️ Distributed Migration Studio
Schema and API changes break things far from where they are made, and engineers rarely see the full blast radius before shipping. I built a Next.js/React migration workspace backed by 5 TypeScript microservices on AWS that shows the impact of a change across 53 components and lets engineers review generated migration plans before execution. Event processing is idempotent in PostgreSQL, with 0 duplicate effects across 1,000+ replayed events. When p95 latency hit 8.7 s at 100 users, I traced requests with OpenTelemetry, made the API asynchronous, cached the dependency graph and autoscaled on queue depth, bringing p95 down to 2.0 s and errors from 3.1% to 0.1%.
<br>*TypeScript · Next.js · PostgreSQL · AWS · OpenTelemetry* · [Repo](https://github.com/lakshaym7/distributed-migration-studio)

### ⚡ LLM Agent for GPU Kernel Optimization
Hand-tuning GPU kernels is slow and depends on expert intuition, so I built an LLM agent that tunes Triton kernels on its own, producing kernels 1.4× faster across 6 operators and 40 shapes. Feeding it Nsight Compute profiles and a memory of past attempts let it reach 95% of the best speed in 38% fewer trials. Alongside it I wrote a Triton W4A16 matrix-multiply kernel for Llama 3.1 8B with a fuzzing verifier, running 1.5× faster than dequantize-then-multiply with all 1,000+ fuzzed shapes within error bounds.
<br>*Python · CUDA · Triton · LLM Agents*

### 🚨 Real-Time Fall Detection &nbsp;`Best Paper, IEEE ICDSBS 2025`
Most fall detectors raise the alarm after someone is already on the floor. This system pairs OpenPifPaf pose estimation with ARIMA forecasting to flag 87% of falls 750 ms before they happen. I scaled it to 200 camera streams with Kafka and PyFlink at 20,000 events/s and 150 ms p99 latency, and made Cassandra writes idempotent so that 20 crash tests produced 0 lost or duplicate alerts.
<br>*Python · OpenPifPaf · Kafka · PyFlink · Cassandra* · [Paper](https://ieeexplore.ieee.org/document/11031929)

---

## Research

### ⚛️ QMuTrf, Multimodal Transformer for Radiology Reporting &nbsp;`manuscript under review`
Radiologists lose hours turning chest X-rays into written reports, and most automated captioners produce generic text that misses the subtle findings that matter. I fine-tuned three vision transformers (ViT, DEiT, BEiT) with variational quantum circuits and connected them to a GPT-2 decoder through cross-attention, then ran a full ablation across qubit counts and circuit depth. The strongest configuration reached a ROUGE-L of 0.614 on the Indiana University Chest X-ray dataset and produced the most diagnostically complete captions of any variant.
<br>*PyTorch · PennyLane · Vision Transformers · GPT-2* · [Repo](https://github.com/lakshaym7/Medical-Image-Captioning)

### 🩻 Uncertainty-Aware Medical Vision-Language Model
AI-written X-ray reports can state wrong findings with full confidence. I fine-tuned SmolVLM with QLoRA on 7,024 image-report pairs and scored uncertainty for each finding, identifying incorrect findings at 0.82 AUROC. Letting the model abstain on its 20% least certain predictions cut errors by 21%.
<br>*PyTorch · SmolVLM · QLoRA · Uncertainty Estimation*

### 🧬 Multimodal DL Framework for Pancreatic Cancer Prognosis &nbsp;`in progress`
Predicting pancreatic cancer outcomes from a single data type is unreliable, and clinicians rarely get a signal for how much to trust a prediction. I am building a fusion framework that combines CT imaging with genomic, proteomic and clinical data, paired with a confidence score that stays independent of the usual prognostic factors. Early results explain 86.9% of cross-modal disagreement and surface tumor heterogeneity that standard clinical features miss.
<br>*PyTorch · Multimodal Fusion · Medical Imaging*

### 🤖 SimVLA, Vision-Language-Action for Robotics
A single vision-language-action model that takes a natural-language instruction and a camera view and outputs robot actions directly, conditioning manipulation on language from end to end with no task-specific logic per command.
<br>*Python · PyTorch · Robotics*

---

## Publications

- **Real-Time Fall Detection Using ARIMA** &nbsp;`Best Paper, IEEE ICDSBS 2025`
  <br>A multi-camera, multi-person fall detection system pairing OpenPifPaf pose estimation with ARIMA time-series forecasting for real-time anomaly detection.
  <br>[![IEEE Xplore](https://img.shields.io/badge/IEEE%20Xplore-00629B?style=flat&logo=ieee&logoColor=white)](https://ieeexplore.ieee.org/document/11031929)

- **Enhancing Solar Cell Defect Detection through a Generalized Hybrid Transfer Learning Model** &nbsp;`Book Chapter`
  <br>A hybrid CNN and classical ML approach with LDA dimensionality reduction, reaching 97.41% accuracy on the ELPV electroluminescence dataset.
  <br>[![ResearchGate](https://img.shields.io/badge/ResearchGate-00CCBB?style=flat&logo=researchgate&logoColor=white)](https://www.researchgate.net/publication/395066049_Enhancing_Solar_Cell_Defect_Detection_through_a_Generalized_Hybrid_Transfer_Learning_Model_Synergized_with_Machine_Learning_Classifier)

---

## Open Source

- **HippoRAG** (OSU NLP Group) &nbsp;![Merged](https://img.shields.io/badge/🚀%20merged%20%26%20shipped-brightgreen?style=flat) &nbsp;[PR #184](https://github.com/OSU-NLP-Group/HippoRAG/pull/184)
  <br>Designed a pluggable storage interface so users can swap vector databases with full backward compatibility, fixed cross-platform import failures by loading each backend only when selected (cutting peak memory 33%), and added a 36-test suite across 4 configurations. Merged in 7 days with no changes requested.

- **Apache Cassandra** &nbsp;![In Review](https://img.shields.io/badge/⏳%20awaiting%20maintainer%20approval-yellow?style=flat)
  <br>Contributing to Cassandra's tooling through the project's ticket and code-review workflow, with a patch currently in review.

---

## Technical Skills

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)

**AI & LLMs**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat&logo=nvidia&logoColor=white)
![Triton](https://img.shields.io/badge/Triton-GPU%20Kernels-informational?style=flat)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![PennyLane](https://img.shields.io/badge/PennyLane-Quantum%20ML-informational?style=flat)

**Full-Stack & Backend**

![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)

**Data & Databases**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat&logo=amazondynamodb&logoColor=white)
![Cassandra](https://img.shields.io/badge/Cassandra-1287B1?style=flat&logo=apachecassandra&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)

**Cloud, Infra & Reliability**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat&logo=opentelemetry&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**AI Developer Tools**

![Claude Code](https://img.shields.io/badge/Claude%20Code-191919?style=flat&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI%20API-412991?style=flat&logo=openai&logoColor=white)
![Cursor](https://img.shields.io/badge/Cursor-000000?style=flat)
![Copilot](https://img.shields.io/badge/GitHub%20Copilot-000000?style=flat&logo=githubcopilot&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-informational?style=flat)

---

## 📊 GitHub Stats

<div align="center">

![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=lakshaym7&theme=tokyo-night&hide_border=true&area=true)

![Streak](https://streak-stats.demolab.com?user=lakshaym7&theme=tokyonight&hide_border=true)

<!-- 3D contribution calendar. Uncomment after adding .github/workflows/profile-3d.yml and letting it run once, otherwise it shows as a broken image.
![3D Contributions](./profile-3d-contrib/profile-night-rainbow.svg)
-->

</div>

---

## 🎓 Education

- **MS in Computer Science**, University of Southern California &nbsp;`2025 to 2027`
- **BTech in Computer Science and Engineering**, Vellore Institute of Technology, Chennai &nbsp;`2021 to 2025`

<div align="center">
<br>
<i>Open to full-time roles in AI engineering, product engineering and applied ML starting 2027.</i>
</div>
