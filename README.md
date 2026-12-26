[![Devaprasath K. — AI Engineering and Full-Stack AI Development](./dk.svg)](https://devaprasath-k.vercel.app/)

<p align="center">
  <a href="https://devaprasath-k.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-2353D1?style=for-the-badge&amp;logo=vercel&amp;logoColor=white" alt="Portfolio" /></a>
  <a href="https://devaprasath-k.vercel.app/resume"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-304463?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Résumé" /></a>
  <a href="https://www.linkedin.com/in/devaprasath-k-a5079332b/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:devaprasathkanagaraj28@gmail.com"><img src="https://img.shields.io/badge/Email-B43E34?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email" /></a>
</p>

I'm **Devaprasath K.**, a B.Tech student in **Artificial Intelligence and Data Science** at Mahendra Engineering College in Namakkal, India. I expect to graduate in 2028.

I build tools for people who need to check an AI system’s work. In ResearchMind AI, that means finding the passages behind an answer. In DataInsight AI, it means spotting a feature that gives away the target before anyone trusts the model’s score.

## Selected projects

### [ResearchMind AI](https://github.com/devaprasathk28-dot/Researchmind_ai) · Scientific literature

When I compare papers, I want to know where their methods differ and which passages support a claim. I built a workspace that brings paper search, comparison and critique together. It uses sentence embeddings to retrieve related passages from ChromaDB and supplies that context to a language model.

`FastAPI` `Next.js` `Sentence Transformers` `ChromaDB`　 [Read the case study →](https://devaprasath-k.vercel.app/projects/researchmind-ai)

### [DataInsight AI](https://github.com/devaprasathk28-dot/DataInsight-AI) · Dataset quality

A high validation score can hide target leakage. I built checks for leakage, class imbalance and distribution drift alongside a dataset readiness score. SHAP helps explain which factors influenced the score, and what-if simulations let users compare possible fixes before changing the data.

`Python` `scikit-learn` `SHAP` `React`　 [Read the case study →](https://devaprasath-k.vercel.app/projects/datainsight-ai)

### [MailGuard AI](https://github.com/devaprasathk28-dot/MAILGUARD-AI) · Email security

Spelling changes can hide familiar spam phrases. I combined word and character TF-IDF features with a calibrated linear SVM. The review interface puts the classification alongside sender identity checks and suspicious links so a reviewer can inspect each signal.

`scikit-learn` `FastAPI` `PostgreSQL` `React`　 [Read the case study →](https://devaprasath-k.vercel.app/projects/mailguard-ai)

## When should a system withhold a prediction?

This question connects two of my projects in materials science and sensor monitoring.

**[AI-TriboTwin](https://github.com/devaprasathk28-dot/AI-Tribo-Twin)** · I built a workspace for studying friction and wear. The Cambridge Tow model estimates the coefficient of friction. For a separate set of composite experiments, the software blocks predictions until each run can be matched to a specimen and the wear measurements use consistent units. [Scientific ML case study →](https://devaprasath-k.vercel.app/projects/ai-tribotwin)

**[TRUSTLOOP](https://github.com/devaprasathk28-dot/TRUSTLOOP)** · In this team project, we used ESP32 devices and DS18B20 temperature sensors to investigate whether a sudden change came from the environment or a faulty sensor. The Python service processes readings over MQTT and can mark a reading as uncertain when the evidence is inconclusive. [IoT case study →](https://devaprasath-k.vercel.app/projects/trustloop)

<details>
<summary><strong>Four more projects · desktop software, analytics and recommendations</strong></summary>

- **[Cognitive AI](https://github.com/devaprasathk28-dot/Cognitive-AI-Cognitive-Fatigue-Wellbeing-OS)** tracks desktop activity locally and estimates fatigue from usage patterns. I explored two desktop interfaces using PyQt6 and Electron. [Case study](https://devaprasath-k.vercel.app/projects/cognitive-ai)
- **[ALPHAHUNT AI](https://github.com/devaprasathk28-dot/Stock_Prediction)** was a hackathon collaboration on market screening. We combined technical indicators with generated explanations to help users investigate market signals. [Case study](https://devaprasath-k.vercel.app/projects/alphahunt-ai)
- **[Financial Intelligence Platform](https://github.com/devaprasathk28-dot/financial-intelligence-platform)** compares historical returns, moving averages and risk across equities. I developed the analysis from a Power BI dashboard into a FastAPI and React application. [Case study](https://devaprasath-k.vercel.app/projects/financial-intelligence-platform)
- **[CINIVERSE](https://github.com/devaprasathk28-dot/Movie-recomender)** represents movie descriptions as TF-IDF vectors and ranks similar films by cosine similarity. [Case study](https://devaprasath-k.vercel.app/projects/ciniverse) · [Try the app](https://cineverse-recomender.vercel.app)

</details>

## Skills and tools

### 💻 Programming

<p>
  <img src="https://img.shields.io/badge/Python-326891?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-2864AC?style=for-the-badge&amp;logo=typescript&amp;logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-856700?style=for-the-badge&amp;logo=javascript&amp;logoColor=white" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Java-AC4316?style=for-the-badge&amp;logo=openjdk&amp;logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&amp;logo=cplusplus&amp;logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/SQL-3C5273?style=for-the-badge" alt="SQL" />
</p>

### 🧠 Machine learning and generative AI

<p>
  <img src="https://img.shields.io/badge/scikit--learn-AE5204?style=for-the-badge&amp;logo=scikitlearn&amp;logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/XGBoost-213C61?style=for-the-badge" alt="XGBoost" />
  <img src="https://img.shields.io/badge/SHAP-4F4896?style=for-the-badge" alt="SHAP" />
  <img src="https://img.shields.io/badge/Hugging%20Face-876000?style=for-the-badge&amp;logo=huggingface&amp;logoColor=white" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/ChromaDB-3F5378?style=for-the-badge" alt="ChromaDB" />
</p>

I use sentence embeddings and vector search for retrieval-augmented generation (RAG). For supervised learning, I work with classification, regression, feature engineering and model evaluation.

### 📊 Data analysis and visualization

<p>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&amp;logo=pandas&amp;logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/NumPy-345782?style=for-the-badge&amp;logo=numpy&amp;logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/SciPy-165799?style=for-the-badge&amp;logo=scipy&amp;logoColor=white" alt="SciPy" />
  <img src="https://img.shields.io/badge/Plotly-424B8B?style=for-the-badge&amp;logo=plotly&amp;logoColor=white" alt="Plotly" />
  <img src="https://img.shields.io/badge/Power%20BI-865C05?style=for-the-badge" alt="Power BI" />
</p>

### 🌐 Web and desktop development

<p>
  <img src="https://img.shields.io/badge/FastAPI-007568?style=for-the-badge&amp;logo=fastapi&amp;logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React-126580?style=for-the-badge&amp;logo=react&amp;logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-141A22?style=for-the-badge&amp;logo=nextdotjs&amp;logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-036783?style=for-the-badge&amp;logo=tailwindcss&amp;logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/PyQt6-267747?style=for-the-badge&amp;logo=qt&amp;logoColor=white" alt="PyQt6" />
  <img src="https://img.shields.io/badge/Electron-394D63?style=for-the-badge&amp;logo=electron&amp;logoColor=white" alt="Electron" />
</p>

### 🗄️ Storage and development tools

<p>
  <img src="https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/SQLite-095A83?style=for-the-badge&amp;logo=sqlite&amp;logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Git-C14024?style=for-the-badge&amp;logo=git&amp;logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/Docker-1665AE?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Jupyter-A9400B?style=for-the-badge&amp;logo=jupyter&amp;logoColor=white" alt="Jupyter" />
  <img src="https://img.shields.io/badge/VS%20Code-1165A0?style=for-the-badge" alt="VS Code" />
</p>

**Hardware and IoT** · ESP32 microcontrollers, DS18B20 temperature sensors and MQTT messaging for sensor monitoring.

### How I work

I use **Python and SQL** to inspect data, build models and evaluate results. For web applications, I usually serve the model through **FastAPI** and build the interface with **TypeScript, React and Next.js**.

My current focus is **agentic AI engineering**. I’m exploring how an agent can select a tool, check its output against the source material and ask for clarification when the evidence is incomplete.

[Technical skills](https://devaprasath-k.vercel.app/expertise) · [All case studies](https://devaprasath-k.vercel.app/projects)

## Experience and recognition

| Internship | Organization | Dates |
| :--- | :--- | :--- |
| Deep Learning | New Technology Career Solutions | Jun – Jul 2026 |
| Machine Learning | Algonive | Mar – Jun 2026 |
| Python Development | Saiket Systems | Mar – Apr 2026 |

I worked on Python utilities at Saiket Systems, prepared data and experimented with supervised models at Algonive, and studied neural network workflows through guided experiments at New Technology Career Solutions.

**ET GenAI Hackathon 2026** · Semi-finalist with ALPHAHUNT AI  
**PALS Faculty–Student Development Programme** · Certificate of Merit

[Experience](https://devaprasath-k.vercel.app/experience) · [Achievements](https://devaprasath-k.vercel.app/achievements) · [Certifications](https://devaprasath-k.vercel.app/certifications) · [Credly](https://www.credly.com/users/devaprasath-k.f01f6d3d)

## 🤝 Get in touch

I'm open to **AI and machine learning internships**, research collaborations and open-source work. If you're testing retrieval quality or building tools for ML evaluation, [send me an email](mailto:devaprasathkanagaraj28@gmail.com).

<p align="center">
  <a href="https://leetcode.com/u/Devaprasath_28/"><img src="https://img.shields.io/badge/LeetCode-915A04?style=for-the-badge&amp;logo=leetcode&amp;logoColor=white" alt="LeetCode" /></a>
  <a href="https://www.hackerrank.com/profile/devaprasathkana1"><img src="https://img.shields.io/badge/HackerRank-146D48?style=for-the-badge&amp;logo=hackerrank&amp;logoColor=white" alt="HackerRank" /></a>
  <a href="https://www.geeksforgeeks.org/profile/devaprasathkq83p"><img src="https://img.shields.io/badge/GeeksforGeeks-247242?style=for-the-badge&amp;logo=geeksforgeeks&amp;logoColor=white" alt="GeeksforGeeks" /></a>
  <a href="https://www.kaggle.com/devaprasath28k"><img src="https://img.shields.io/badge/Kaggle-126D96?style=for-the-badge&amp;logo=kaggle&amp;logoColor=white" alt="Kaggle" /></a>
  <a href="https://x.com/devaprasath28"><img src="https://img.shields.io/badge/X-161B22?style=for-the-badge&amp;logo=x&amp;logoColor=white" alt="X" /></a>
</p>

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:101A2B,50:19365E,100:2353D1&amp;height=125&amp;section=footer&amp;text=Keep%20Learning%20%7C%20Keep%20Building&amp;fontSize=27&amp;fontColor=FFFFFF&amp;animation=fadeIn&amp;fontAlignY=65" alt="Keep Learning Keep Building" />
</p>
