<div align="center">

# Hi, I'm Temuujin 👋

### AI-Focused Software Engineering Student  
**LLMs · NLP · Reinforcement Learning · Computer Vision · Applied Machine Learning**

I build, evaluate, and deploy machine learning systems, with a particular interest in understanding how models work beneath the API layer.

[![Portfolio](https://img.shields.io/badge/Portfolio-Coming_Soon-111111?style=for-the-badge&logo=vercel&logoColor=white)](#)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Add_Link-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](#)
[![Email](https://img.shields.io/badge/Email-Add_Address-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](#)

</div>

---

## About Me

I am a Software Engineering student at **Kookmin University in Seoul, South Korea**, specializing in AI engineering. My work spans large language models, natural language processing, reinforcement learning, computer vision, and data science.

I enjoy working across the full machine learning lifecycle: collecting and preprocessing data, designing model architectures, training and fine-tuning models, evaluating performance, debugging failure modes, and deploying usable systems. I am especially interested in projects that combine strong technical foundations with practical applications.

- 🇲🇳 From Mongolia, currently studying in South Korea
- 🎓 Software Engineering student at Kookmin University
- 🤖 Interested in AI engineering, applied research, and data science
- 🧠 Primary interests: LLMs, NLP, reinforcement learning, and computer vision
- 🚀 Open to AI/ML internships, research opportunities, and collaborative projects
- 💡 Currently strengthening data structures, algorithms, statistics, and production ML skills

---

## Technical Focus

```text
Large Language Models    Fine-tuning, QLoRA, inference, evaluation, RAG
Natural Language Processing
                         Transformers, embeddings, NER, summarization, ASR, TTS
Reinforcement Learning   DQN, A3C, PPO, policy gradients, environment design
Computer Vision          CNNs, transfer learning, EfficientNet, ViT, OpenCV
Machine Learning         Classification, regression, clustering, time series
ML Engineering           Experiment tracking, deployment, data pipelines, evaluation
```

---

## Tech Stack

### Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

### AI and Machine Learning

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)

### Data and Tools

![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)
![Weights & Biases](https://img.shields.io/badge/Weights_&_Biases-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black)

---

## Featured Projects

### 1. GPT-Style Language Model Recreation

An educational implementation exploring the core architecture and training pipeline behind autoregressive transformer language models.

**Key work:**

- Implemented transformer components and causal language modelling logic
- Studied tokenization, embeddings, attention, residual connections, and training dynamics
- Focused on understanding GPT systems from first principles rather than treating them as black-box APIs

**Technologies:** `Python` `PyTorch` `Transformers` `Deep Learning`

> Repository link: `https://github.com/<YOUR_GITHUB_USERNAME>/<REPOSITORY_NAME>`

---

### 2. LLM-Based Price Prediction and Deal Detection

Fine-tuned a quantized **Llama 3.1 8B** model to estimate product prices from textual descriptions.

**Key work:**

- Applied 4-bit NF4 quantization for memory-efficient training and inference
- Used QLoRA with LoRA adapters targeting attention projection layers
- Built a custom top-k token-based price prediction approach
- Deployed inference using Modal on an NVIDIA T4 environment
- Worked with model evaluation, checkpoint selection, and inference optimisation

**Technologies:** `Llama 3.1` `QLoRA` `PEFT` `bitsandbytes` `PyTorch` `Modal`

> Repository link: `https://github.com/<YOUR_GITHUB_USERNAME>/<REPOSITORY_NAME>`

---

### 3. Conversational RAG System

Built a retrieval-augmented generation pipeline for grounded, context-aware conversations over external documents.

**Key work:**

- Created persistent vector stores using Chroma
- Experimented with FAISS as an alternative retrieval backend
- Implemented text chunking, embedding generation, conversational memory, and retrieval
- Tuned retriever configuration to improve context coverage
- Explored failure modes such as irrelevant retrieval and context-window limitations

**Technologies:** `LangChain` `Chroma` `FAISS` `Embeddings` `LLMs`

> Repository link: `https://github.com/<YOUR_GITHUB_USERNAME>/<REPOSITORY_NAME>`

---

### 4. Deep Reinforcement Learning Implementations

Implemented and trained multiple reinforcement learning algorithms across Gymnasium, Atari-style, and Super Mario environments.

**Algorithms and concepts:**

- Deep Q-Networks with replay buffers and target networks
- Advantage Actor-Critic and asynchronous multi-agent training
- Proximal Policy Optimisation with Gaussian policies
- Thompson Sampling and Upper Confidence Bound methods
- Reward shaping, exploration schedules, entropy regularisation, and checkpoint evaluation
- CNN-based agents for visual observations

**Selected environments:** `LunarLander` `KungFu` `Super Mario Bros`

**Technologies:** `PyTorch` `Gymnasium` `PPO` `A3C` `DQN` `CNNs`

> Repository link: `https://github.com/<YOUR_GITHUB_USERNAME>/<REPOSITORY_NAME>`

---

### 5. Computer Vision Experiments

Developed image classification and visual representation learning projects using convolutional networks and transformer-based architectures.

**Key work:**

- Fine-tuned EfficientNet models using transfer learning and data augmentation
- Built image classification pipelines with evaluation and preprocessing
- Studied Vision Transformer patch embeddings, class tokens, positional embeddings, attention blocks, and MLP heads
- Explored feature detection, two-view geometry, and Visual SLAM concepts

**Technologies:** `PyTorch` `TensorFlow` `EfficientNet` `Vision Transformer` `OpenCV`

> Repository link: `https://github.com/<YOUR_GITHUB_USERNAME>/<REPOSITORY_NAME>`

---

### 6. NLP Pipeline Collection

A collection of applied NLP and speech-processing experiments.

**Included work:**

- Named entity recognition
- Text classification using TF-IDF and Naive Bayes
- Summarisation and translation pipelines
- Whisper automatic speech recognition
- SpeechT5 text-to-speech
- Sentence embeddings and semantic similarity
- Text cleaning, vectorisation, and hybrid token-character modelling

**Technologies:** `Transformers` `NLTK` `scikit-learn` `Whisper` `SpeechT5`

> Repository link: `https://github.com/<YOUR_GITHUB_USERNAME>/<REPOSITORY_NAME>`

---

## What I Am Currently Working On

- Recreating and studying transformer language models from first principles
- Improving practical LLM evaluation and fine-tuning workflows
- Building stronger foundations in algorithms, databases, statistics, and system design
- Learning how to move machine learning projects from notebooks into reliable applications
- Developing a professional AI engineering portfolio
- Practising LeetCode and strengthening problem-solving skills

---

## Education and Training

### Kookmin University

**Bachelor's Degree in Software Engineering**  
Seoul, South Korea

Relevant areas of study include:

- Data Structures and Algorithms
- Databases
- Object-Oriented Programming
- Statistics and Numerical Analysis
- Web Development
- Logic Circuit Design
- Machine Learning and Artificial Intelligence

### Additional Training

Completed coursework in:

- Machine Learning
- Deep Learning
- AI Engineering
- Computer Vision
- LLM Engineering
- Reinforcement Learning
- NLP and Transformer Models

---

## Engineering Principles

- Understand the system before optimising it
- Measure performance instead of trusting intuition
- Treat failed experiments as evidence, not wasted work
- Build reproducible training and evaluation pipelines
- Prefer clear implementations over unnecessary abstraction
- Use APIs as tools, not substitutes for understanding
- Document decisions, limitations, and failure modes honestly

---

## Languages

- **Mongolian:** Native
- **Korean:** Advanced, TOPIK Level 5
- **English:** Upper-intermediate
- **Russian:** Working proficiency

---

## GitHub Statistics

<!-- Replace YOUR_GITHUB_USERNAME in the URLs below. -->

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=YOUR_GITHUB_USERNAME&show_icons=true&hide_border=true" alt="Temuujin's GitHub statistics" />

<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_GITHUB_USERNAME&layout=compact&hide_border=true" alt="Temuujin's most used languages" />

</div>

---

## Beyond Code

When I am not training models or debugging dependency conflicts created by software ecosystems apparently designed as social experiments, I enjoy:

- Music, especially rock, metal, post-punk, indie, and classical music
- Manga and stories focused on discipline, growth, and self-mastery
- Photography and visual art
- Football
- Gaming
- Learning across technology, mathematics, and philosophy

---

## Contact

I am interested in AI engineering, machine learning, NLP, applied research, and collaborative technical projects.

- **Portfolio:** `https://<YOUR_PORTFOLIO_URL>`
- **LinkedIn:** `https://www.linkedin.com/in/<YOUR_LINKEDIN_USERNAME>`
- **Email:** `<YOUR_EMAIL_ADDRESS>`
- **Location:** Seoul, South Korea / Ulaanbaatar, Mongolia

<div align="center">

### Let's build something intelligent and useful.

*Powered by curiosity and an unreasonable number of checkpoints.*

</div>
