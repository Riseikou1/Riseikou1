<div align="center">

Temuujin Gerelt-Och



AI Engineering · NLP · Large Language Models · Reinforcement Learning · Computer Vision

I build, train, evaluate, and deploy machine-learning systems, with a particular interest in understanding what happens beneath the abstraction layer.





</div>

<div align="center">

About •Projects •Architecture •Stack •Stats •Contact

</div>

About Me

I am a Software Engineering student at Kookmin University in Seoul, originally from Mongolia. My main interests are large language models, natural language processing, reinforcement learning, computer vision, and the engineering required to move models from notebooks into usable systems.

I enjoy the complete machine-learning lifecycle: preparing data, designing architectures, training and fine-tuning models, evaluating results, investigating failure modes, and deploying inference pipelines. I am currently open to AI/ML internships, research opportunities, part-time roles, and technical collaborations.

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

<details>
<summary><strong>More about my current direction</strong></summary>
<br>

Recreating transformer-based language models from first principles

Improving practical LLM fine-tuning, retrieval, inference, and evaluation workflows

Strengthening data structures, algorithms, statistics, databases, and system design

Converting experimental notebooks into reproducible applications

Practising interview-style problem solving through NeetCode and LeetCode

Building a professional portfolio for AI engineering and applied research roles

</details>

Selected Projects

GPT-Style Language Models from Scratch



An educational implementation focused on the architecture and training logic behind autoregressive transformer language models.

<details>
<summary><strong>Expand project details</strong></summary>
<br>

Problem

Modern LLM libraries make inference convenient, but they can hide the mechanics that determine model behaviour and training stability.

What I explored

Tokenisation and embedding representations

Causal self-attention and masking

Multi-head attention

Residual connections and normalisation

Transformer blocks and autoregressive generation

Training dynamics, loss behaviour, and model scaling

Main objective

Understand GPT-style systems from first principles instead of treating the model as an unexplained API endpoint wearing a very expensive trench coat.

</details>

LLM Price Prediction and Deal Detection



Fine-tuned a quantised Llama 3.1 8B model to estimate product prices from textual descriptions and support deal-detection workflows.

<details>
<summary><strong>Expand model and training details</strong></summary>
<br>

Used 4-bit NF4 quantisation for memory-efficient fine-tuning and inference

Applied LoRA adapters to attention projection layers

Configuration included r=32, alpha=64, and dropout=0.1

Trained with gradient accumulation, cosine scheduling, and paged AdamW

Built a top-k next-token weighting method for numerical price estimation

Deployed inference on Modal using an NVIDIA T4 environment

Evaluated checkpoints and investigated prediction failures

Core tools: PyTorch Transformers PEFT bitsandbytes Modal

</details>

Conversational Retrieval-Augmented Generation



A document-grounded conversational pipeline combining embeddings, vector retrieval, memory, and LLM generation.

<details>
<summary><strong>Expand pipeline details</strong></summary>
<br>

Built persistent vector stores with Chroma

Experimented with FAISS as an alternative backend

Implemented document cleaning, chunking, embedding, and retrieval

Added conversational memory for follow-up questions

Tuned retrieval depth and context coverage

Investigated irrelevant retrieval, weak grounding, and context-window limitations

flowchart LR
    A[Documents] --> B[Clean and chunk]
    B --> C[Embeddings]
    C --> D[(Vector store)]
    Q[User question] --> E[Retriever]
    D --> E
    E --> F[Relevant context]
    F --> G[LLM + conversation memory]
    G --> H[Grounded response]

</details>

Deep Reinforcement Learning Agents



Implemented and trained reinforcement-learning agents across Gymnasium, Atari-style, and Super Mario environments.

<details>
<summary><strong>Expand algorithms and experiments</strong></summary>
<br>

Implemented concepts

DQN with experience replay, target networks, epsilon-greedy exploration, and soft updates

A3C with actor-critic learning and asynchronous agents

PPO with Gaussian policies, clipped objectives, entropy regularisation, and value loss

Thompson Sampling and Upper Confidence Bound bandit strategies

CNN policies for visual observations

Reward shaping, checkpoint selection, and evaluation sampling

Selected environments

LunarLander

KungFu-style Atari environments

Super Mario Bros stages 6-4, 7-4, and 8-4

Experimental lesson

The Mario work involved local optima, action-space design, seed sensitivity, limited compute, and the timeless research tradition of discovering that “more training” is not itself an algorithm.

</details>

Computer Vision Experiments



Computer-vision work spanning real-time landmark detection, image classification, transfer learning, and transformer-based visual representations.

<details>
<summary><strong>Expand vision work</strong></summary>
<br>

Hand tracking, pose estimation, face detection, and face mesh projects

Transfer learning with EfficientNetB0 and EfficientNetV2B0

Data augmentation and image-classification evaluation

Vision Transformer patch embeddings, positional embeddings, class tokens, attention blocks, and MLP heads

Exploration of feature detection, two-view geometry, and Visual SLAM concepts

</details>

Machine Learning and Problem Solving



<details>
<summary><strong>Expand learning areas</strong></summary>
<br>

My broader machine-learning work includes:

Regression and classification

Clustering and dimensionality reduction

Association-rule learning

Natural-language processing

Deep learning and model selection

Time-series forecasting and evaluation

Self-organising maps, restricted Boltzmann machines, and autoencoders

My problem-solving practice includes linked lists, heaps, greedy algorithms, graph traversal, recursion, arrays, queues, and other data-structure patterns that interview platforms repeatedly repackage as new forms of suffering.

</details>

Public Repository Shortcuts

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

How I Build AI Systems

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

<details>
<summary><strong>Engineering principles</strong></summary>
<br>

Understand the system before optimising it.

Measure performance instead of trusting intuition.

Treat failed experiments as evidence, not wasted work.

Build reproducible training and evaluation pipelines.

Prefer clear implementations over decorative abstraction.

Use APIs as tools, not substitutes for understanding.

Document decisions, limitations, and failure modes honestly.

</details>

Technical Toolkit

<details open>
<summary><strong>AI and machine learning</strong></summary>
<br>



</details>

<details>
<summary><strong>Languages</strong></summary>
<br>



</details>

<details>
<summary><strong>Engineering and experimentation</strong></summary>
<br>



</details>

Education and Languages

Area

Details

University

Kookmin University, Seoul

Degree

Bachelor's in Software Engineering

Relevant study

Data structures, algorithms, databases, OOP, statistics, numerical analysis, web development, logic circuits, AI and ML

Mongolian

Native

Korean

Advanced, TOPIK Level 5

English

Upper-intermediate

Russian

Working proficiency

GitHub Activity

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=Riseikou1&show_icons=true&include_all_commits=true&hide_border=true&theme=transparent" alt="Temuujin's GitHub statistics" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Riseikou1&layout=compact&langs_count=8&hide_border=true&theme=transparent" alt="Temuujin's most used GitHub languages" />

<br>

<img src="https://streak-stats.demolab.com?user=Riseikou1&hide_border=true&theme=transparent" alt="Temuujin's GitHub contribution streak" />

</div>

GitHub language cards measure code stored in public repositories, not actual skill level. Apparently percentages require disclaimers because humans will rank one another using anything with coloured bars.

Beyond Code

<details>
<summary><strong>Interests outside engineering</strong></summary>
<br>

Rock, metal, post-punk, indie, and classical music

Manga and stories about discipline, growth, and self-mastery

Photography and visual art

Football, especially Real Madrid

Gaming

Technology, mathematics, and philosophy

</details>

Contact

I am interested in AI engineering, machine learning, NLP, applied research, internships, and collaborative technical projects.

<div align="center">



Building intelligent systems, one unreasonable experiment at a time.

</div>

<!--
Profile README setup:
1. Create or use the public repository: https://github.com/Riseikou1/Riseikou1
2. Place this file at the repository root as README.md.
3. GitHub will automatically render it on the profile page.
4. Third-party dynamic cards can occasionally be rate-limited. Their links are safe to remove without affecting the rest of the README.
-->
