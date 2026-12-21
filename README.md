<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/Language-EN-111111?style=for-the-badge" alt="English"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/Language-KO-6B7280?style=for-the-badge" alt="한국어"></a>
</p>
<p align="center"><sub>Switch language / 언어 전환</sub></p>

<p align="center">
  <a href="https://entangelk.github.io/entangelk/"><img src="https://img.shields.io/badge/Portfolio-Live_Site-3a4ee0?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live portfolio — entangelk.github.io/entangelk"></a>
  <a href="https://entangelk.github.io/entangelk/#intro"><img src="https://img.shields.io/badge/%E2%96%B6_1--min_Intro-KO_%7C_EN-111111?style=for-the-badge" alt="1-minute intro video — Korean and English"></a>
</p>
<p align="center"><sub>Decision case studies, told as judgment / 의사결정 케이스 스터디</sub></p>

# Hi, I'm entangelk

> **AI Product Builder × AI-Augmented Engineering**<br />
> My background is in operations, business planning, and data analysis. I turn work problems into product flows, build with AI, and use implementation and experiment evidence to decide what to change or stop.

## Intro videos

<table>
<tr>
<td width="50%" valign="top">

**1 minute · ad_ko.mp4**

https://github.com/user-attachments/assets/fb68ad64-1589-4e17-98c4-a67e5231c7d5

</td>
<td width="50%" valign="top">

**3 minutes · Intuitive**

<a href="https://streamable.com/cd9qrk"><img src="./docs/assets/intro-3min-intuitive.jpg" alt="3-minute intuitive intro video" width="100%"></a>

[▶ Watch on Streamable](https://streamable.com/cd9qrk)

</td>
</tr>
</table>

<details>
<summary>More 1-minute videos</summary>

<table>
<tr>
<td width="50%" valign="top">

**English**

https://github.com/user-attachments/assets/9470b845-b59b-41fa-afc7-782c456412b8

</td>
<td width="50%" valign="top">

**1min_v3_master.mp4**

https://github.com/user-attachments/assets/05fddc97-0a09-4347-881d-289cd3fa5aac

</td>
</tr>
</table>

</details>

<details>
<summary>More 3-minute videos</summary>

<table>
<tr>
<td width="50%" valign="top">

**Animation**

<a href="https://streamable.com/zsggw4"><img src="./docs/assets/intro-3min-animation.jpg" alt="Animation 3-minute video" width="100%"></a>

[▶ Watch on Streamable](https://streamable.com/zsggw4)

</td>
<td width="50%" valign="top">

**Museum**

<a href="https://streamable.com/ygppxr"><img src="./docs/assets/intro-3min-museum.jpg" alt="Museum 3-minute video" width="100%"></a>

[▶ Watch on Streamable](https://streamable.com/ygppxr)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Standard · Version 1**

<a href="https://streamable.com/cqx4s7"><img src="./docs/assets/intro-3min-standard-1.jpg" alt="Standard · Version 1 3-minute video" width="100%"></a>

[▶ Watch on Streamable](https://streamable.com/cqx4s7)

</td>
<td width="50%" valign="top">

**Standard · Version 2**

<a href="https://streamable.com/yejr8a"><img src="./docs/assets/intro-3min-standard-2.jpg" alt="Standard · Version 2 3-minute video" width="100%"></a>

[▶ Watch on Streamable](https://streamable.com/yejr8a)

</td>
</tr>
</table>

</details>

## Decisions in operational work

| Case | Problem and choice | Evidence boundary |
| --- | --- | --- |
| [Customer-center staffing](https://entangelk.github.io/entangelk/experience.html#staffing) | Used Q90 and a conservative option to plan for high-load days hidden by averages | Three fewer staff than the previous year, saving ₩6 million; post-adjustment connection rate exceeded the 90% target |
| [Asset generation and review](https://entangelk.github.io/entangelk/experience.html#assets) | Let reviewers compare, regenerate and review outputs, then continue unfinished work | 16,052 reviewed assets deployed and license terminated; generation API spend ≈40% of the former annual license fee |
| [NLP category matching](https://entangelk.github.io/entangelk/experience.html#nlp) | Connected natural language to existing categories and updated embeddings only for changed data | Since March 2026, used by production agencies for v비즈링 and v프로필 across three mobile carriers; owned the automatic-production module |
| [Internal automation](https://entangelk.github.io/entangelk/experience.html#automation) | Connected repetitive reporting and collection to web tasks with human exception handling | Monthly reports for four services every month since March 2025: two days of work by an experienced planner generated in under half a day |

## Products in active use and development

### [AI Writer System](https://github.com/entangelk/ai_writte_system) · In development

A writing workspace for long-form creators to find earlier settings and events while drafting. **Consistency tracking is the product hypothesis**, so memory retrieval and review sit alongside generation.

Draft → check the source behind a memory suggestion → approve or reject → retrieve it during later writing. Generated prose arrives in a side pad and changes the manuscript only when adopted. Drafting, generation, memory review and retrieval are connected in one local workspace. I use it for my own writing, dogfooding the product and improving the analysis display and review workflow from issues encountered during use.

[Experience and implementation evidence](https://entangelk.github.io/entangelk/case-studies.html#writer)

### [Ddalgak On-Premise · Long-Form AI Video Production System](https://entangelk.github.io/entangelk/experience.html#video) · Company product, in progress

The backend of an enterprise AI video production solution ([product page](https://www.ddalgak.co.kr/solution), Korean) installed on the customer's own GPU server, so source material never leaves it. A Korean-language brief becomes a scenario, scene images, video, narration and background music. I designed an experience where requesters work with **video intent and scenarios instead of generation workflows**.

An approved brief becomes a character/location table and a shot/segment plan, then passes validation gates before running as jobs across **five models** — video, image, LLM, voice and music. Segment revision, re-assembly and narration/BGM regeneration are supported. The render model was settled after comparison trials.

My project contribution is 85%. I own service planning, architecture, the full backend and management of two working developers; frontend development is handled separately.

On a test GPU server, the brief-to-master path, including segment revision, runs end to end. I cut CMS read-API p95 from about 4.7 s to 0.16 s or less on real GPU-server data, with response bodies unchanged. Installer authentication relay and integrated packaging are in progress; model-specific quality review and real-world adoption come next. Source is private.

### AI-agent content channels · Personal project, started December 2026

I designed an agent harness for blog and short-form content and use it to run four channels for “Oyun”, a virtual persona made with AI. Agents research topics and produce drafts, images and short videos; **code checks citations against sources, inserts affiliate and AI-generated disclosures and runs pre-publish checks**. Publishing and scheduling go through the Blogger and YouTube APIs and browser automation for Naver; I set direction and standards.

[Blogger](https://partyoyun.blogspot.com/) · [Naver Blog](https://blog.naver.com/entangel) · [YouTube](https://www.youtube.com/@brand_oyun) · [Naver Clip](https://clip.naver.com/@oyun_daily). Views and revenue are not yet measured; the automation repository is private.

## Technical foundations and research

- **[Verified RAG](https://entangelk.github.io/entangelk/experience.html#rag)** — An MVP for foundational AI-service capabilities in the CEO-led task force. My project contribution is 90%, and I currently test it during development.
- **[Assessment Spec Harness](https://github.com/entangelk/assessment_poc)** — A supporting PoC checking assignment/rubric mismatches, with deterministic reproducibility checked on synthetic examples.
- **[Agent Memory System](https://github.com/entangelk/agent-memory-system-public)** — Explored shared memory across AI clients. The canonical-record/search-cache separation carries into AI Writer.
- **[Logo Workbench](https://github.com/entangelk/logo_image)** · **[Harness IR](https://github.com/entangelk/Harness_ir)** — Research into segmentation failures and structured extraction, distinct from validated product outcomes.
- **Constraint-search research series** — [HW-WFC](https://github.com/entangelk/hw-wfc), [Circle-WFC](https://github.com/entangelk/circle-wfc), [T-WFC](https://github.com/entangelk/T-WFC). Recorded tested successes and failure conditions. Corridor generation remains a follow-up hypothesis for Circle-WFC.
- **[Q-PSA](https://github.com/entangelk/Q-PSA_Pr)** — A separate perturbation experiment inspired by WFC. Stopped after layer removal raised PPL 3.65× versus 1.05× for the baseline, with scoring roughly 1,300× slower.

## How I work

Start with the problem and existing task, choose the experience and scope, then build with AI and preserve regression evidence. **Working implementation and user benefit require different evidence.** Connect each product decision to the relevant evidence.

[Decisions and technical evidence — PROJECTS.md](https://github.com/entangelk/entangelk/blob/main/PROJECTS.md)


## Contact

**Email:** [kdtyohan@gmail.com](mailto:kdtyohan@gmail.com)  
**LinkedIn:** [entangelk](https://www.linkedin.com/in/entangelk/)
