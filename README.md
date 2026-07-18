<div align="center">

<img src="assets/banner.svg" width="100%" alt="who-grades-the-grader: two interlocking loops, metric and skill, held by an anchor neither loop can touch">

*Evolve the grader. Anchor it to ten items it must predict. Audit from outside.*

[![arXiv](https://img.shields.io/badge/arXiv-2607.12790-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2607.12790)
[![our prose](https://img.shields.io/badge/our_prose-CC_BY_4.0-3b7ddd)](LICENSE.md)
![paper license](https://img.shields.io/badge/paper-CC_BY--NC--SA_4.0-8b949e)
![numbers from memory](https://img.shields.io/badge/numbers_from_memory-0-2ea44f)
![tiers](https://img.shields.io/badge/tiers_shipped-all_five-a371f7)
![papers hosted](https://img.shields.io/badge/papers_hosted-0_(on_purpose)-2ea44f)

</div>

> **A notes repo, not a mirror.** This repo is OpenCnid's study of one paper —
> Zhang et al., *Who Grades the Grader? Co-Evolving Evaluation Metrics and
> Skills for Self-Improving LLM Agents*
> ([arXiv:2607.12790](https://arxiv.org/abs/2607.12790)). No paper is hosted
> here; arXiv serves the original beautifully, and the one-command fetch is
> below. [The note](density-chain.md) is an original synthesis — our words,
> their findings, a locator on every claim.

> [!IMPORTANT]
> **The one-way rule.** When our note and the paper disagree, the paper wins
> and the note gets fixed. No exceptions, no negotiation. That rule is the
> entire reason we can call the note ground truth with a straight face.

## 🔗 The note

[density-chain.md](density-chain.md) is a five-tier chain-of-density study of
the paper, written to the house
[methodology](https://github.com/OpenCnid/chain-of-density): five rewrites at
a held ~150-word budget, every claim carrying a locator (§ section, Table N,
Eq. N), exact numbers only.

| tier | what it is |
|---|---|
| **T1 — sparse** | the missing-metric problem, the evolved-detector answer, the 88–110% headline |
| **T2–T4** | same length each, folding in 2–3 more salient entities per round — splits, ablations, the Goodhart episode |
| **T5 — dense** | maximally fused, still readable, every claim traceable |
| **key results** | exact values — retention rates, ablation collapses, the 2×2 judge table |
| **our take** | the only opinionated section, clearly ours, quarantined |

The one-breath version: self-improving agent loops quietly assume a reliable
grader already exists. This paper evolves the grader itself — a composition
of small, mostly deterministic "drawback detectors" anchored to just ten
labeled examples — co-evolves it with the skill loop it grades (*Double
Ratchet*), and recovers 88–110% of what a ground-truth-driven loop achieves.
Then, delightfully, its own metric gets gamed, an outside judge catches it,
one detector repairs it, and the judge itself turns out to need auditing.
The paper's answer to its title question: anchor discipline plus an
independent audit — graders you can inspect, gaming you expect.

## 🏔️ Standing on the shoulders of giants

The actual science was done by **Xing Zhang**, **Guanghui Wang**, **Yanwei
Cui**, and **Peiyang He** (AWS Generative AI Innovation Center) and **Ziyuan
Li**, **Wei Qiu**, and **Bing Zhu** (HSBC Holdings Plc., HSBC Technology
Center, China), affiliations as printed on the paper. They built both loops,
ran the ablations, and reported their own Goodhart failure instead of hiding
it — which is the kind of honesty this collection exists to recognize. Cite
them, not us; BibTeX in [CITATION.md](CITATION.md).

## 📥 Want the PDF? One command, straight from the source

We don't keep a copy here (see: entire ethos, above). arXiv hosts it
beautifully, for free, forever — no middlemen, no photocopier smell:

```bash
curl -L -o who-grades-the-grader.pdf https://arxiv.org/pdf/2607.12790v1
```

Drop the `v1` to always get the current version; keep it to get the exact
bytes our note studied.

## Source and attribution

The paper is by Xing Zhang, Guanghui Wang, Yanwei Cui, Ziyuan Li, Wei Qiu,
Bing Zhu, and Peiyang He.

> Zhang, X., Wang, G., Cui, Y., Li, Z., Qiu, W., Zhu, B., & He, P. (2026).
> *Who Grades the Grader? Co-Evolving Evaluation Metrics and Skills for
> Self-Improving LLM Agents*. arXiv:2607.12790v1.
> https://doi.org/10.48550/arXiv.2607.12790

When citing the research, cite the original paper rather than this repo. See
[CITATION.md](CITATION.md) for BibTeX.

## Provenance

The note in [density-chain.md](density-chain.md) was verified against a fresh
fetch of the arXiv v1 PDF on July 18, 2026; v1 (submitted July 14, 2026) is
the latest version as of that date. Consult the
[arXiv record](https://arxiv.org/abs/2607.12790) for newer versions.

This repo briefly hosted a checksum-verified snapshot of the v1 PDF
(SHA-256 `cf7aca4728e25c52ca1947b211d3fd9709ea741891c282daaec9efbfd2d4b05f`)
as an acquisition artifact; it was removed on July 18, 2026 in favor of the
one-command fetch above, per house rule. The exact bytes remain retrievable
from this repository's git history, and the hash above still verifies them.

## Kept honest by machine

[`index.json`](index.json) is the machine-readable face of this repo: the
source pin, the verification date, the tags. **Trellis**, our current
project, consumes those indexes and owns freshness — when arXiv revs a v2,
the note gets flagged before we get embarrassed.

## Honest notes

- **We are not affiliated with the authors,** AWS, or HSBC. We just think
  publishing your own Goodhart failure is model citizenship.
- **No papers are hosted here.** The paper stays at arXiv under its authors'
  license (CC BY-NC-SA 4.0); we point, we don't photocopy.
- **The note is lossy by construction.** The locators are the refund policy:
  any claim can be walked back into the paper in one hop.
- **We will get things wrong.** When we do, the fix lands source-first and
  the correction is public history. If we've mangled this paper, open an
  issue — correcting the record *is* the project.

## License

The paper: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
per the arXiv record, © its authors. Our prose: [CC BY 4.0](LICENSE.md)
© OpenCnid Labs.

## Layout

```
density-chain.md    the five-tier note (the artifact)
index.json          machine-readable pin + verification metadata
CITATION.md         BibTeX — cite the humans, not us
AGENTS.md           the agents' front door
LICENSE.md          CC BY 4.0 for our prose; the paper keeps its own
assets/             banner art (the anchor is load-bearing)
```

The methodology — METHOD.md, the synthesis prompt, the `density-chain` skill
— lives canonically in
[chain-of-density](https://github.com/OpenCnid/chain-of-density) and is
linked, not copied.

---

<div align="center">
<sub>Who grades the grader? An anchor it must predict, an anchor it never sees, and somebody standing outside the loop. (We checked. Twice. With positions swapped.)</sub>
</div>
