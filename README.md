<div align="center">

# Hi, I'm Rama Panji Nararendra Cahaya

**Data Science Undergraduate @ Universitas Teknologi Yogyakarta** · Machine Learning · Computer Vision · Vision-Language-Action (VLA) · Simulation

`rama.5231811033@student.uty.ac.id` · `ramapanjinararendra@gmail.com`

[![ORCID](https://img.shields.io/badge/-ORCID-A6CE39?style=flat&logo=orcid&logoColor=white)](https://orcid.org/0009-0006-8931-6213)
[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rama-panji-n-c-084992283)
[![Email](https://img.shields.io/badge/-Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:ramapanjinararendra@gmail.com)

</div>

---

### About Me

Data Science undergraduate at Universitas Teknologi Yogyakarta (GPA 3.88/4.00) focused on **Machine Learning, Vision-Language-Action (VLA) policies, Computer Vision, and Robotics Simulation**. I like building and debugging models from first principles in PyTorch and NumPy (from compact flow-matching VLAs and Transformers to classic ML and RL), with an emphasis on controlled ablations and closed-loop evaluation rather than trusting offline loss alone.

On the production side, I have shipped end-to-end ML systems during my internship, including a LightGBM dynamic pricing pipeline served through a Flask API and React dashboard.

---

### Tech Stack

**ML, Vision & Simulation**
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/-Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![ONNX](https://img.shields.io/badge/-ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/-LightGBM-9ACD32?style=flat-square)
![NumPy](https://img.shields.io/badge/-NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/-Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![PyBullet](https://img.shields.io/badge/-PyBullet-4B5563?style=flat-square)

**Languages**
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![R](https://img.shields.io/badge/-R-276DC3?style=flat-square&logo=r&logoColor=white)
![C++](https://img.shields.io/badge/-C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)

**Backend & Data**
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/-Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Express](https://img.shields.io/badge/-Express-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Drizzle](https://img.shields.io/badge/-Drizzle_ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=black)
![REST API](https://img.shields.io/badge/-REST_API-005571?style=flat-square)

**Frontend**
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TailwindCSS](https://img.shields.io/badge/-TailwindCSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Infra**
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)
![CI/CD](https://img.shields.io/badge/-CI%2FCD-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

### Featured ML, Robotics & Vision Projects

#### Compact $\pi_0$-Style VLA Single-GPU Ablations: [compact-vla-ablations](https://github.com/notnsas/compact-vla-ablations)
Controlled single-factor systems study of a compact Vision-Language-Action policy (825.0M total / 371.8M trainable parameters on `SmolVLM2-500M-Video-Instruct` with a 32-layer Llama-style rectified flow-matching action suffix) built from scratch in PyTorch and evaluated in PyBullet Language-Table on a single 15 GB GPU.
- **Vision token bottleneck:** Cutting dual-camera tokens from 1,088 to 128 yields a **4.1x T4 training speedup** (4.48 vs 1.10 samp/s) and eliminates batch-size-2 OOM.
- **Closed-loop vs offline loss:** Diagnosed an action-normalization SNR paradox where widening bounds drops offline flow-matching MSE 5.8x yet collapses closed-loop success by 19.1 pp (24.2% vs 43.3%, exact McNemar $p = 4.31 \times 10^{-4}$).
- **Reproducible evaluation:** Frozen SHA-256 verified $N=160$ benchmark (reaching 60.8% core success with progressive training at `exec=2` and 57.5% at 4.4 Hz with `NUM_EULER=2`), full raw JSONL logs, rollout videos, and honest negative results on DAgger variants.
`PyTorch` · `SmolVLM2` · `Flow Matching` · `PyBullet` · `VLA`

#### Transformer From Scratch: [attention-is-all-you-need-scratch](https://github.com/notnsas/attention-is-all-you-need-scratch)
From-scratch PyTorch implementation of the Transformer architecture, covering scaled dot-product self-attention, multi-head attention, and positional encoding.
`PyTorch`

#### Computer Vision: Fall Detection & Face Recognition
CNN-based fall detection system and fine-tuned MobileFaceNet pipeline for classroom face recognition.
`PyTorch` · `CNN` · `MobileFaceNet`

#### BERT + LSTM for Aspect-Based Sentiment Analysis
Hybrid BERT + LSTM architecture designed for Aspect-Based Sentiment Analysis (ABSA).
`PyTorch` · `NLP`

#### Classical ML From Scratch: [cs229-ml-from-scratch](https://github.com/notnsas/cs229-ml-from-scratch)
SVM, Neural Networks, LightGBM, and Decision Trees implemented purely from scratch in NumPy following Stanford CS229.
`NumPy`

#### Reinforcement Learning From Scratch
N-Armed Bandit and Markov Decision Process (MDP) algorithms implemented from scratch with NumPy.
`NumPy` · `RL`

---

### Full-Stack, MLOps & Open-Source Projects

#### Kerja Praktik (Dynamic Pricing Deployment): [server](https://github.com/notnsas/kerja-praktik-server) · [client](https://github.com/notnsas/kerja-praktik-client) · [docs](https://github.com/notnsas/kerja-praktik-document) · [deployment](https://kerja-praktik-server.onrender.com/)
Production internship project deploying a LightGBM hotel dynamic pricing model into a Flask + React web application.
`Python` · `LightGBM` · `Flask` · `React` · `Vite`

#### Booking Platform (Hotel PMS SaaS)
Multi-tenant hotel property management platform (booking, availability calendar, dynamic pricing) inspired by Beds24, currently in beta.
`Next.js 16` · `Express` · `Drizzle ORM` · `TanStack Query` · `Docker`
> Private repo (in active development)

#### Docker Model Deploy: [docker-model-deploy](https://github.com/notnsas/docker-model-deploy)
Containerized ML model deployment web app supporting real-time and batch (CSV/Excel) inference, CSV joins, and Pydantic validation.
`Flask` · `Tailwind CSS` · `Pydantic` · `Docker`

#### Fraud Detection Backend
Backend service for fraud detection pairing a trained ML model with a production-style API.
`Python`

#### Calendar Library Fork: [ilamy-calendar](https://github.com/notnsas/ilamy-calendar) *(independent fork)*
Independently developed fork of an open-source React calendar library supporting month/week/day/year views, drag-and-drop, resource views, and RFC 5545 recurring events.
`TypeScript` · [ilamy.dev](https://ilamy.dev)

#### LNReader Plugin
Open-source contribution: built and shipped a source plugin merged into [LNReader/lnreader-plugins](https://github.com/LNReader/lnreader-plugins).
`TypeScript`

---

### Experience

**Data Science Intern** | PT Genius Utama Indonesia · Lombok Utara, Indonesia (Jan 2026 - May 2026)
- Built a **LightGBM forecasting model** for 12-month-ahead room pricing (2027), including data preprocessing and feature engineering.
- Collaborated with hotel management domain experts to clean and restructure 2 years of historical booking data into reliable pricing recommendations.
- Built and deployed a **Flask API backend** for real-time model inference.
- Built a **React dashboard** to visualize 12-month price projections for decision-makers.

---

### Education & Certifications

**Universitas Teknologi Yogyakarta** (2023 - present)
BSc in Data Science · GPA 3.88/4.00 (127 credits)

**Full Stack Open, University of Helsinki** (2026)
- Full Stack Web Development: 7 ECTS, Grade 5
- Relational Databases: 1 ECTS
- Containers: 1 ECTS

---

### Live Demos

| Project | Link |
|---|---|
| Dynamic Pricing Hotel | [kerja-praktik-server.onrender.com](https://kerja-praktik-server.onrender.com/) |
| Pokedex (Full Stack Open CI/CD) | [fs-pokedex-2y8h.onrender.com](https://fs-pokedex-2y8h.onrender.com) |
| Phonebook App | [fullstack-phonebook-app-j7gn.onrender.com](https://fullstack-phonebook-app-j7gn.onrender.com) |
| Note App (Next.js) | [note-app-nextjs-kappa.vercel.app](https://note-app-nextjs-kappa.vercel.app) |
| Blogs App (Next.js) | [blogs-app-nextjs-kappa.vercel.app](https://blogs-app-nextjs-kappa.vercel.app) |
| Frontend Dev Coursework | [teknik-pengembangan-frontend.vercel.app](https://teknik-pengembangan-frontend.vercel.app) |
| Frontend Dev (Web) Coursework | [teknik-pengembangan-frontend-web.vercel.app](https://teknik-pengembangan-frontend-web.vercel.app) |

---

### Get in Touch

Feel free to reach out for ML/robotics research collaboration, engineering roles, or technical discussions.

<div align="center">
<i>Currently exploring: Compact Vision-Language-Action (VLA) policies, robotics simulation, world models, and Reinforcement Learning for control and dynamic pricing</i>
</div>
