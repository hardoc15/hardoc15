<img src="assets/title.svg" width="100%" alt="Title page: Interpretable models for biomedical systems, and a few other things I have built. Harrison Cohen: UNC Chapel Hill; ACM Lab, UNC School of Medicine; PaperTrail. On the right, an animated plot of tau spreading across a two-hemisphere connectome." />

> **Abstract.** I'm a CS and Data Science student at UNC Chapel Hill, graduating December 2027. Most of my research is about making models of biological systems that you can actually read: fitting equations where people usually fit neural networks, and keeping a neural network only where nothing simpler works. I've worked on tau in Alzheimer's disease, cardiac ultrasound, T-cell receptor binding and, for my thesis, drug resistance in prostate cancer. I also co-founded PaperTrail, which helps undergraduates find research labs.

## 1&nbsp;&nbsp;Research

My main project is in Guorong Wu's lab at the UNC School of Medicine. We forecast how tau spreads through the brain from PET scans. I rebuilt the model in PyTorch so that the spread happens on a differentiable graph Laplacian and the local reaction is a symbolic expression behind L0 gates. During training, the gates switch off terms the data doesn't support, so what's left is an equation like (1):

<img src="assets/eq1.svg" width="100%" alt="Equation 1: dx_i/dt = -rho (Lx)_i + alpha x_i (1 - x_i). The spurious terms 0.31 x cubed, 0.07 sin x and 0.02 exp x are struck out and removed." />

On 5-fold CV this beats the no-change baseline by 17% MAE and 25% RMSE. Figure 1 has the other projects.

<img src="assets/figure1.svg" width="100%" alt="Figure 1, four panels: (a) regional tau SUVR over time with symbolic-model fits; (b) a left-ventricle contour predicted on an echocardiogram; (c) a TCR by HLA cross-attention map; (d) PSA under intermittent androgen deprivation with a UDE fit." />

**Figure 1.** (a) ACM Lab, 2026–: tau SUVR by region over time, with the symbolic model's fit for each region. The title page shows the same process on the connectome. (b) Bai Lab, 2025: a U-Net with a DenseNet121 encoder segments the left ventricle for an implantable heart-failure monitor. I annotated the training frames myself, and the work is in a manuscript now under review. (c) MD Anderson, summer 2026, with Tao Wang: cross-attention in an ESM-C dual encoder for TCR–HLA compatibility. The protein encoder couldn't tell some HLA alleles apart, so I added a DNA branch with SNP FiLM conditioning. (d) My senior thesis: a universal differential equation for PSA under intermittent androgen deprivation, where a neural network learns the part of the dynamics the mechanistic model gets wrong. Panels (a), (c) and (d) are illustrations of each method, not results.

## 2&nbsp;&nbsp;PaperTrail

<img src="assets/papertrail-network.png" width="46%" align="right" alt="PaperTrail's network view: a student at the centre, linked to departments at UNC and Duke." />

[PaperTrail](https://www.mypapertrail.org) ranks professors and labs by how closely their papers match a student's interests, then helps the student write to them. I co-founded it in March 2026, and it's in private beta.

It runs on Next.js, a FastAPI backend and Postgres. The professor catalogue is built from OpenAlex, then every professor is checked against the web by an LLM before anyone can see them, so a student doesn't end up writing to someone who retired in 2019. Matching uses embeddings of each researcher's papers, plus a co-author graph that drives the network view on the right.

<br clear="right"/>

## 3&nbsp;&nbsp;Timeline

<img src="assets/timeline.svg" width="100%" alt="Gantt chart: Bai Lab May to December 2025; ACM Lab from January 2026; PaperTrail from March 2026; MD Anderson June to August 2026; senior thesis from September 2026; B.S. in December 2027." />

## 4&nbsp;&nbsp;Other projects

- [**2048Bot**](https://github.com/hardoc15/2048Bot): for COMP 560 I compared six agents (random, greedy, minimax, expectimax and two TD-learned n-tuple nets) against a random tile spawner, one that places tiles to hurt you and one that places them to help.
- [**mini LLM inference server**](https://github.com/hardoc15/build-a-mini-llm-inference-server): a small transformer with a KV cache, paged attention, continuous batching and a streaming API, built to understand how vLLM works.
- [**Transformer from scratch**](https://github.com/hardoc15/attention-is-all-you-need-build-the-transformer-from-scratch): the 2017 encoder–decoder, through label smoothing and beam search.

## Acknowledgments

Thanks to Guorong Wu, Tao Wang and the Bai Lab for taking on an undergrad.

<sub>Contact: [hardoc@unc.edu](mailto:hardoc@unc.edu) · [LinkedIn](https://www.linkedin.com/in/harrison-cohen-a49350332/)</sub>
