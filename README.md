<div align="center">

# Temuujin Gerelt-Och

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2800&pause=900&color=58A6FF&center=true&vCenter=true&width=760&lines=Software+Engineering+Student+%40+Kookmin+University;Building+LLMs%2C+RL+Agents%2C+and+Computer+Vision+Systems;Learning+Models+Below+the+API+Layer)](https://git.io/typing-svg)

**AI Engineering · NLP · Large Language Models · Reinforcement Learning · Computer Vision**

I build, train, evaluate, and deploy machine-learning systems, with a particular interest in understanding what happens beneath the abstraction layer.

[![GitHub](https://img.shields.io/badge/GitHub-Riseikou1-181717?style=for-the-badge&logo=github)](https://github.com/Riseikou1)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Temuujin_Gerelt--Och-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/temuujin-gerelt-och-69b455334/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Repository-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://github.com/Riseikou1/portfolio)
[![Email](https://img.shields.io/badge/Email-temka4705%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:temka4705@gmail.com)

![Profile views](https://komarev.com/ghpvc/?username=Riseikou1&style=flat-square&label=Profile+views)

</div>

---

<div align="center">

[About](#about-me) •
[Projects](#selected-projects) •
[Architecture](#how-i-build-ai-systems) •
[Stack](#technical-toolkit) •
[Stats](#github-activity) •
[Contact](#contact)

</div>

## About Me

I am a **Software Engineering student at Kookmin University in Seoul**, originally from Mongolia. My main interests are large language models, natural language processing, reinforcement learning, computer vision, and the engineering required to move models from notebooks into usable systems.

I enjoy the complete machine-learning lifecycle: preparing data, designing architectures, training and fine-tuning models, evaluating results, investigating failure modes, and deploying inference pipelines. I am currently open to **AI/ML internships, research opportunities, part-time roles, and technical collaborations**.

```python
class Temuujin:
    university = "Kookmin University"
    major = "Software Engineering"
    location = ["Seoul, South Korea", "Ulaanbaatar, Mongolia"]

    focus = {
        "LLMs": ["transformers", "QLoRA", "RAG", "evaluation"],
        "RL": ["DQN", "A3C", "PPO", "policy optimisation"],
        "Vision": ["CNNs", "EfficientNet", "ViT", "OpenCV"],
        "Engineering": ["PyTorch", "deployment", "experimentation"]
    }

    currently = "Building stronger models, systems, and fundamentals"
```

<details>
<summary><strong>More about my current direction</strong></summary>
<br>

- Recreating transformer-based language models from first principles
- Improving practical LLM fine-tuning, retrieval, inference, and evaluation workflows
- Strengthening data structures, algorithms, statistics, databases, and system design
- Converting experimental notebooks into reproducible applications
- Practising interview-style problem solving through NeetCode and LeetCode
- Building a professional portfolio for AI engineering and applied research roles

</details>

---

## Selected Projects

### GPT-Style Language Models from Scratch

[![Repository](https://img.shields.io/badge/Open-GGPPTT-181717?style=flat-square&logo=github)](https://github.com/Riseikou1/GGPPTT)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

An educational implementation focused on the architecture and training logic behind autoregressive transformer language models.

<details>
<summary><strong>Expand project details</strong></summary>
<br>

**Problem**

Modern LLM libraries make inference convenient, but they can hide the mechanics that determine model behaviour and training stability.

**What I explored**

- Tokenisation and embedding representations
- Causal self-attention and masking
- Multi-head attention
- Residual connections and normalisation
- Transformer blocks and autoregressive generation
- Training dynamics, loss behaviour, and model scaling

**Main objective**

Understand GPT-style systems from first principles instead of treating the model as an unexplained API endpoint wearing a very expensive trench coat.

</details>

---

### LLM Price Prediction and Deal Detection

![Llama](https://img.shields.io/badge/Llama_3.1-8B-5B5BD6?style=flat-square)
![QLoRA](https://img.shields.io/badge/Fine--tuning-QLoRA-8A2BE2?style=flat-square)
![Modal](https://img.shields.io/badge/Deployment-Modal-000000?style=flat-square)

Fine-tuned a quantised **Llama 3.1 8B** model to estimate product prices from textual descriptions and support deal-detection workflows.

<details>
<summary><strong>Expand model and training details</strong></summary>
<br>

- Used 4-bit NF4 quantisation for memory-efficient fine-tuning and inference
- Applied LoRA adapters to attention projection layers
- Configuration included `r=32`, `alpha=64`, and `dropout=0.1`
- Trained with gradient accumulation, cosine scheduling, and paged AdamW
- Built a top-k next-token weighting method for numerical price estimation
- Deployed inference on Modal using an NVIDIA T4 environment
- Evaluated checkpoints and investigated prediction failures

**Core tools:** `PyTorch` `Transformers` `PEFT` `bitsandbytes` `Modal`

</details>

---

### Conversational Retrieval-Augmented Generation

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Chroma](https://img.shields.io/badge/Vector_DB-Chroma-7C3AED?style=flat-square)
![FAISS](https://img.shields.io/badge/Retrieval-FAISS-0467DF?style=flat-square)

A document-grounded conversational pipeline combining embeddings, vector retrieval, memory, and LLM generation.

<details>
<summary><strong>Expand pipeline details</strong></summary>
<br>

- Built persistent vector stores with Chroma
- Experimented with FAISS as an alternative backend
- Implemented document cleaning, chunking, embedding, and retrieval
- Added conversational memory for follow-up questions
- Tuned retrieval depth and context coverage
- Investigated irrelevant retrieval, weak grounding, and context-window limitations

```mermaid
flowchart LR
    A[Documents] --> B[Clean and chunk]
    B --> C[Embeddings]
    C --> D[(Vector store)]
    Q[User question] --> E[Retriever]
    D --> E
    E --> F[Relevant context]
    F --> G[LLM + conversation memory]
    G --> H[Grounded response]
```

</details>

---

### Deep Reinforcement Learning Agents

![DQN](https://img.shields.io/badge/Algorithm-DQN-3776AB?style=flat-square)
![A3C](https://img.shields.io/badge/Algorithm-A3C-FF6F00?style=flat-square)
![PPO](https://img.shields.io/badge/Algorithm-PPO-8A2BE2?style=flat-square)

Implemented and trained reinforcement-learning agents across Gymnasium, Atari-style, and Super Mario environments.

<details>
<summary><strong>Expand algorithms and experiments</strong></summary>
<br>

**Implemented concepts**

- DQN with experience replay, target networks, epsilon-greedy exploration, and soft updates
- A3C with actor-critic learning and asynchronous agents
- PPO with Gaussian policies, clipped objectives, entropy regularisation, and value loss
- Thompson Sampling and Upper Confidence Bound bandit strategies
- CNN policies for visual observations
- Reward shaping, checkpoint selection, and evaluation sampling

**Selected environments**

- LunarLander
- KungFu-style Atari environments
- Super Mario Bros stages 6-4, 7-4, and 8-4

**Experimental lesson**

The Mario work involved local optima, action-space design, seed sensitivity, limited compute, and the timeless research tradition of discovering that “more training” is not itself an algorithm.

</details>

---

### Computer Vision Experiments

[![Repository](https://img.shields.io/badge/Open-computer__vision-181717?style=flat-square&logo=github)](https://github.com/Riseikou1/computer_vision)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![EfficientNet](https://img.shields.io/badge/Model-EfficientNet-00A98F?style=flat-square)
![ViT](https://img.shields.io/badge/Model-Vision_Transformer-EF4444?style=flat-square)

Computer-vision work spanning real-time landmark detection, image classification, transfer learning, and transformer-based visual representations.

<details>
<summary><strong>Expand vision work</strong></summary>
<br>

- Hand tracking, pose estimation, face detection, and face mesh projects
- Transfer learning with EfficientNetB0 and EfficientNetV2B0
- Data augmentation and image-classification evaluation
- Vision Transformer patch embeddings, positional embeddings, class tokens, attention blocks, and MLP heads
- Exploration of feature detection, two-view geometry, and Visual SLAM concepts

</details>

---

### Machine Learning and Problem Solving

[![ML Repository](https://img.shields.io/badge/Open-Machine_Learning-181717?style=flat-square&logo=github)](https://github.com/Riseikou1/Machine_Learning)
[![NeetCode Repository](https://img.shields.io/badge/Open-NeetCode_Submissions-181717?style=flat-square&logo=github)](https://github.com/Riseikou1/neetcode-submissions)

<details>
<summary><strong>Expand learning areas</strong></summary>
<br>

My broader machine-learning work includes:

- Regression and classification
- Clustering and dimensionality reduction
- Association-rule learning
- Natural-language processing
- Deep learning and model selection
- Time-series forecasting and evaluation
- Self-organising maps, restricted Boltzmann machines, and autoencoders

My problem-solving practice includes linked lists, heaps, greedy algorithms, graph traversal, recursion, arrays, queues, and other data-structure patterns that interview platforms repeatedly repackage as new forms of suffering.

</details>

---

## Public Repository Shortcuts

<div align="center">

<a href="https://github.com/Riseikou1/GGPPTT">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=Riseikou1&repo=GGPPTT&hide_border=true&theme=transparent" alt="GGPPTT repository card" />
</a>
<a href="https://github.com/Riseikou1/computer_vision">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=Riseikou1&repo=computer_vision&hide_border=true&theme=transparent" alt="Computer vision repository card" />
</a>
<a href="https://github.com/Riseikou1/Machine_Learning">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=Riseikou1&repo=Machine_Learning&hide_border=true&theme=transparent" alt="Machine learning repository card" />
</a>
<a href="https://github.com/Riseikou1/neetcode-submissions">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=Riseikou1&repo=neetcode-submissions&hide_border=true&theme=transparent" alt="NeetCode submissions repository card" />
</a>

</div>

---

## How I Build AI Systems

```mermaid
flowchart TD
    A[Define the problem] --> B[Collect and inspect data]
    B --> C[Build a reproducible baseline]
    C --> D[Design or adapt the model]
    D --> E[Train and track experiments]
    E --> F[Evaluate metrics and failure cases]
    F --> G{Good enough?}
    G -- No --> H[Change data, architecture, or objective]
    H --> E
    G -- Yes --> I[Package and deploy inference]
    I --> J[Monitor, document, and improve]
```

<details>
<summary><strong>Engineering principles</strong></summary>
<br>

1. Understand the system before optimising it.
2. Measure performance instead of trusting intuition.
3. Treat failed experiments as evidence, not wasted work.
4. Build reproducible training and evaluation pipelines.
5. Prefer clear implementations over decorative abstraction.
6. Use APIs as tools, not substitutes for understanding.
7. Document decisions, limitations, and failure modes honestly.

</details>

---

## Technical Toolkit

<details open>
<summary><strong>AI and machine learning</strong></summary>
<br>

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)

</details>

<details>
<summary><strong>Languages</strong></summary>
<br>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

</details>

<details>
<summary><strong>Engineering and experimentation</strong></summary>
<br>

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)
![Weights & Biases](https://img.shields.io/badge/Weights_&_Biases-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black)
![Modal](https://img.shields.io/badge/Modal-000000?style=flat-square&logo=modal&logoColor=white)

</details>

---

## Education and Languages

| Area | Details |
|---|---|
| **University** | Kookmin University, Seoul |
| **Degree** | Bachelor's in Software Engineering |
| **Relevant study** | Data structures, algorithms, databases, OOP, statistics, numerical analysis, web development, logic circuits, AI and ML |
| **Mongolian** | Native |
| **Korean** | Advanced, TOPIK Level 5 |
| **English** | Upper-intermediate |
| **Russian** | Working proficiency |

---

## GitHub Activity

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=Riseikou1&show_icons=true&include_all_commits=true&hide_border=true&theme=transparent" alt="Temuujin's GitHub statistics" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Riseikou1&layout=compact&langs_count=8&hide_border=true&theme=transparent" alt="Temuujin's most used GitHub languages" />

<br>

<img src="https://streak-stats.demolab.com?user=Riseikou1&hide_border=true&theme=transparent" alt="Temuujin's GitHub contribution streak" />

</div>

> GitHub language cards measure code stored in public repositories, not actual skill level. Apparently percentages require disclaimers because humans will rank one another using anything with coloured bars.

---

## Beyond Code

<details>
<summary><strong>Interests outside engineering</strong></summary>
<br>

- Rock, metal, post-punk, indie, and classical music
- Manga and stories about discipline, growth, and self-mastery
- Photography and visual art
- Football, especially Real Madrid
- Gaming
- Technology, mathematics, and philosophy

</details>

---

## Contact

I am interested in **AI engineering, machine learning, NLP, applied research, internships, and collaborative technical projects**.

<div align="center">

[![Email](https://img.shields.io/badge/Email-temka4705%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:temka4705@gmail.com)
[![LinkedIn](https://img.shields.io/badge/Connect_on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/temuujin-gerelt-och-69b455334/)
[![GitHub](https://img.shields.io/badge/Explore_my-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/Riseikou1)

### Building intelligent systems, one unreasonable experiment at a time.

</div>

<!--
Profile README setup:
1. Create or use the public repository: https://github.com/Riseikou1/Riseikou1
2. Place this file at the repository root as README.md.
3. GitHub will automatically render it on the profile page.
4. Third-party dynamic cards can occasionally be rate-limited. Their links are safe to remove without affecting the rest of the README.
-->
