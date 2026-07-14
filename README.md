# AICG: Asymmetric Information-Gain-Guided Causally Consistent Fine-Grained Reasoning Grounding (Under Review)

The repo is the official implement of "AICG: Asymmetric Information-Gain-Guided Causally Consistent Fine-Grained Reasoning Grounding".


<div align=center>
<img width="98%" src="assets/overview.png"/>
</div>

## 💡 Motivation
<div align=center>
<img width="98%" src="assets/motivation.png"/>
</div>
Current GRPO-based reasoning grounding methods (e.g., Seg-Zero) reward the final localization result, but do not ensure that the reasoning process is causally consistent with that result. As shown above, the model may reason about one object in `&lt;think&gt;` while localizing another, producing seemingly correct grounding backed by hallucinated reasoning. This motivates AICG, which uses asymmetric information-gain-guided causal intervention to strengthen the matching between the reasoning trajectory and the final localization.

---

## 📊 Results
### Quantitative Results
Performance on The ReasonSeg-Zero-Shot benchmark.
<div align=center>
<img width="58%" src="assets/reasonseg-zero-shot.png"/>
</div>


### Qualitative Examples
Qualitative comparisons of reasoning-region consistency between Seg-Zero and AICG on RefCOCOs.

<div align=center>
<img width="98%" src="assets/examples.png"/>
</div>
