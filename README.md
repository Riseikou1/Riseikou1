[![Temuujin Gerelt-Och · Language models and retrieval. The curve plots two rotary embedding frequencies from Jarvisn’t.](assets/profile/rotary.svg)](https://github.com/Riseikou1/Jarvisn-t/blob/main/jarvisnt/gpt.py)

I train language models and build tools for exploring scientific literature. I’m from Mongolia and study software engineering at **Kookmin University** in Seoul. My research interests include multimodal learning and world models.

**[Portfolio](https://temuujn.tech/)** &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/temuujin-gerelt-och/) &nbsp; · &nbsp; [Email](mailto:temka4705@gmail.com)

## Selected projects

<table>
  <tr>
    <td width="50%" valign="top">
      <p><strong>Research GAP</strong></p>
      <p align="center"><a href="https://research-gap.site/"><img width="100%" src="assets/profile/research-gap-evidence.webp" alt="Research GAP highlights a gap in clinical validation for multilingual question answering."></a></p>
      <p>Checks a proposed research gap against passages from published papers.</p>
      <a href="https://research-gap.site/">Demo</a> · <a href="https://temuujn.tech/work/research-gap">Case study</a>
    </td>
    <td width="50%" valign="top">
      <p><strong>Jarvisn’t</strong></p>
      <p align="center"><a href="https://jarvisnt.vercel.app/"><img width="91%" src="assets/profile/jarvisnt.webp" alt="Jarvisn’t chat interface with a prompt box and a model status notice."></a></p>
      <p>I trained a 24-layer Transformer on four H100s and fine-tuned it for chat.</p>
      <a href="https://jarvisnt.vercel.app/">Demo</a> · <a href="https://github.com/Riseikou1/Jarvisn-t">Code</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><strong>Deal Detection</strong></p>
      <p align="center"><a href="https://dealfinder-nu.vercel.app/"><img width="100%" src="assets/profile/deal-finder.webp" alt="Deal Finder homepage showing a headphone search with a budget of $150."></a></p>
      <p>Flags prices below the median for the same product and condition.</p>
      <a href="https://dealfinder-nu.vercel.app/">Demo</a> · <a href="https://github.com/Riseikou1/deal_finder">Code</a>
    </td>
    <td width="50%" valign="top">
      <p><strong>Portfolio Design</strong></p>
      <p align="center"><a href="https://designportfolio-six-zeta.vercel.app/"><img width="95%" src="assets/profile/portfolio-template.webp" alt="Portfolio Design in dark mode with an ink landscape and a red sun."></a></p>
      <p>An open-source React and TypeScript template for research portfolios.</p>
      <a href="https://designportfolio-six-zeta.vercel.app/">Demo</a> · <a href="https://github.com/Riseikou1/design_portfolio">Code</a>
    </td>
  </tr>
</table>

<details>
<summary><strong>The math behind the header</strong></summary>

I used the [rotary embedding formula in Jarvisn’t](https://github.com/Riseikou1/Jarvisn-t/blob/main/jarvisnt/gpt.py) to draw a point for each of 2,048 token positions. Two angles place each point on a torus. One moves around the ring and the other around its tube. Connecting the points in order traces the curve.

For position `p`, the angle for frequency pair `k` is `p × 100000^(−2k/128)` radians. I used `k = 13` around the ring and `k = 8` around the tube.

</details>

<details>
<summary><strong>Technical background and more projects</strong></summary>

**Case studies** · [Research GAP](https://temuujn.tech/work/research-gap) · [Jarvisn’t](https://temuujn.tech/work/jarvisnt)

**Jarvisn’t** · I adapted [Andrej Karpathy’s nanochat](https://github.com/karpathy/nanochat), trained the model in PyTorch, and deployed it on RunPod.

**Training and inference** · PyTorch, distributed training, supervised fine-tuning, LoRA, QLoRA, 4-bit quantization

**Retrieval and deployment** · Embeddings, semantic search, FastAPI, PostgreSQL, Docker, Next.js

[AirDraw](https://github.com/Riseikou1/Hand_Tracking_Canvas) · [Tokenization](https://github.com/Riseikou1/minbpe) · [Machine learning](https://github.com/Riseikou1/Machine_Learning) · [Algorithms](https://github.com/Riseikou1/neetcode-submissions) · [Personal website](https://github.com/Riseikou1/portfolio)

</details>

---

Open to **AI/ML internships and research collaborations**. [temka4705@gmail.com](mailto:temka4705@gmail.com)
