---
title: "Four Days at CODS 2026"
summary: Notes from my first ML research conference, held at DAU, Gandhinagar.
---

From December 13 to 16, I was at [Dhirubhai Ambani University](https://www.daiict.ac.in/) in Gandhinagar for [CODS 2026](https://ikdd.acm.org/cods-2026/) (the 14th ACM IKDD International Conference on Data Science, organized by IKDD).

In January 2026, I attended the [Annual Nepal AI School](https://anais2025.naamii.org.np/) (ANAIS 2025) on a full scholarship. That was mostly sitting in lectures and attending tutorials. CODS 2026, supported by the Student Travel Grant, was my first actual ML/AI research conference, and the first time I stood next to a poster of my own work and had to defend it to strangers.

<figure>
<div class="pics">
<img src="/images/blogs/cods-2026/cods-banner.jpg" alt="Aritra next to the CODS 2026 banner" width="1400" height="1050" style="--r:1.333" loading="lazy">
</div>
<div class="pics">
<img src="/images/blogs/cods-2026/dau-gate.jpg" alt="Entrance of Dhirubhai Ambani University" width="1051" height="1400" style="--r:0.751" loading="lazy">
<img src="/images/blogs/cods-2026/campus-path.jpg" alt="Aritra on a campus path at DAU" width="1050" height="1400" style="--r:0.750" loading="lazy">
<img src="/images/blogs/cods-2026/badge.jpg" alt="CODS 2026 delegate badge" width="1050" height="1400" style="--r:0.750" loading="lazy">
</div>
<figcaption>At CODS 2026 on the DAU campus in Gandhinagar.</figcaption>
</figure>

## Standing at the Poster

Presenting a poster is very different from writing up results on a laptop. When you spend months staring at the same failure modes, you start taking your own assumptions for granted.

At a poster board, someone stops in front of your plots, asks a direct question you didn't anticipate, and pulls the conversation in a direction you hadn't thought about. Most of the best discussions I had during the session were about why frozen visual encoders miss fine-grained hand and facial cues, and what might actually fix temporal modeling and visual grounding.

<figure>
<div class="pics">
<img src="/images/blogs/cods-2026/poster-session.jpg" alt="Aritra explaining the poster to visitors" width="1400" height="788" style="--r:1.777" loading="lazy">
</div>
<div class="pics">
<img src="/images/blogs/cods-2026/poster-group.jpg" alt="Group selfie in the poster hall" width="1400" height="1050" style="--r:1.333" loading="lazy">
</div>
<figcaption>Poster session at CODS 2026.</figcaption>
</figure>

## A Bit About the Work

Our poster from [Exploration Lab](https://exploration-lab.github.io/), IIT Kanpur was titled *"Do VLMs Understand Sign Language?"*. This was joint work with [Sanjeet Singh](https://www.linkedin.com/in/sanjeetiitk/) and [Prof. Ashutosh Modi](https://ashutosh-modi.github.io/).

The question we started with is straightforward: general-purpose Vision-Language Models are now decent at visual QA and short video captions, so what happens if you adapt them for continuous sign language translation?

* **The setup:** Frozen visual representations (VideoMAE-Base clip embeddings or normalized MediaPipe Holistic pose skeletons) paired with LoRA-adapted open-weight VLMs (2B to 8B), plus zero-shot Gemini-2.5-Flash.
* **The benchmarks:** Three sign languages: How2Sign (ASL), iSign (ISL), and PHOENIX-2014T (DGS).
* **The result:** General-purpose visual features are nowhere near enough. Test BLEU-4 stayed at or below 6.54 across all three datasets, far behind specialized sign-language baselines like 24.34 on PHOENIX-2014T.

Scaling the underlying VLM from 2B to 8B did not reliably help, and pose features beat VideoMAE in most runs. When you read the actual outputs, the failure mode is obvious: weak visual grounding and fluent hallucinations. The models produce clean, grammatically correct sentences that sound plausible on the surface while missing what the signer is actually signing.

## Talks and Tutorials That Stuck

I didn't try to sit through everything. A handful of sessions stood out enough that I kept thinking about them afterward.

**Small and Efficient Language Models ([Prof. Mayank Singh](https://mayank4490.github.io/), IIT Gandhinagar).** A three-hour Day 0 tutorial grounded in actual deployment bottlenecks. He separated inference into compute-bound prefill (Time to First Token) and memory-bandwidth-bound decode, walked through [Soket AI Labs](https://soket.ai/)' 26.3B model (3.6B active parameters), and laid out a practical pipeline across pruning, distillation, quantization, and LoRA/QLoRA/S-LoRA.

**VLM Reasoning ([Prof. Venkatesh Babu Radhakrishnan](https://cds.iisc.ac.in/faculty/venky/), IISc Bangalore).** Also on Day 0, and directly relevant to my own work. He traced computer vision from handcrafted features to CLIP and BLIP/BLIP-2, then into the shift toward slower reasoning models, framing deductive, inductive, and abductive reasoning with Chain-of-Thought. Getting to talk with him across the rest of the week was a huge learning experience.

<figure>
<div class="pics">
<img src="/images/blogs/cods-2026/evening-group.jpg" alt="Evening group selfie" width="1400" height="1050" style="--r:1.333" loading="lazy">
</div>
<figcaption>An evening with Prof. Venkatesh Babu Radhakrishnan and the group.</figcaption>
</figure>

**Scaling Frontier AI on TPUs ([Shamik Ray](https://www.linkedin.com/in/shamik-ray), Google).** Most of us only ever work on academic GPU clusters, so hearing how training and serving frontier models actually runs on TPUs at Google's scale was a good reality check.

**[Adobe Research](https://research.adobe.com/).** I followed their sessions closely, especially [Joseph K J](https://josephkj.in/)'s Early Career Highlights talk on generate-evaluate-edit loops for visual design. Separately, [Tejas Indulal Dhamecha](https://www.linkedin.com/in/tejas-indulal-dhamecha-a4824420) told me about his work turning PDFs into podcast-style audio and audiobooks. Unlike a lot of benchmark demos, it is something you can immediately picture yourself using every day.

## Rising Stars

I spent some time talking with four of the CODS 2026 Rising Star awardees: [Rishubh Parihar](https://rishubhpar.github.io/) (IISc Bangalore), [Debajyoti Kar](https://sites.google.com/view/debajyoti-kar/home) (ISI Kolkata), [Pranjal Naman](https://www.linkedin.com/in/pranjalnaman) (IISc Bangalore), and [Abhinav Joshi](https://www.cse.iitk.ac.in/users/ajoshi/) (IIT Kanpur).

Rishubh's work on [*Kontinuous Kontext*](https://snap-research.github.io/kontinuouskontext/) caught my eye immediately. In instruction-based image editing, you usually type a prompt and hope the edit isn't too weak or completely overdone. *Kontinuous Kontext* adds a continuous slider to control edit strength, which feels like the obvious way editing should work.

Beyond their papers, talking to all four gave me a much more grounded picture of what research looks like after undergrad, both in academia and in industry labs.

<figure>
<div class="pics">
<img src="/images/blogs/cods-2026/kontinuous-kontext.jpg" alt="Rishubh Parihar&#39;s Kontinuous Kontext poster" width="1284" height="1400" style="--r:0.917" loading="lazy">
</div>
<figcaption>Checking out Kontinuous Kontext during the poster session.</figcaption>
</figure>

## Three Days at the Stalls

I spent a lot more time at the sponsor stalls than I expected: [Sarvam](https://www.sarvam.ai/), [Google DeepMind](https://deepmind.google/), [Soket AI Labs](https://soket.ai/), [Bodhan AI](https://bodhan.ai/), [IDfy](https://www.idfy.com/), [Amazon Science](https://www.amazon.science/), [Forus Health](https://forushealth.com/), and [InMobi](https://www.inmobi.com/).

Half of it was technical curiosity about what they are actually shipping. The other half was career advice. Over two or three days, I kept asking direct questions about hiring: what ML roles are genuinely open right after a bachelor's degree, when a PhD actually matters, how realistic it is to switch fields inside engineering or move into research later, and how people transition between industry and academia without getting stuck on one side.

Having those conversations face-to-face across startups and large research labs gave me much clearer answers than anything I have read online.

## People, and Rudabai Stepwell

It was great sharing the week with my labmates from Exploration Lab, IIT Kanpur ([Mrinal Devnath](https://www.linkedin.com/in/mrinaldevnath), Areej Ahmad, and [Aryan Arora](https://www.linkedin.com/in/aeryanarora)), and a nice surprise running into my friend [Ridham Patel](https://www.linkedin.com/in/ridhamp4), who was also presenting there.

<figure>
<div class="pics">
<img src="/images/blogs/cods-2026/banner-group.jpg" alt="Group selfie at the CODS 2026 banner" width="1400" height="1050" style="--r:1.333" loading="lazy">
<img src="/images/blogs/cods-2026/ridham-poster.jpg" alt="Selfie in front of the poster" width="1400" height="1050" style="--r:1.333" loading="lazy">
</div>
<figcaption>At the CODS banner with labmates and a few of the Rising Stars, and at Ridham Patel's poster.</figcaption>
</figure>

My favorite part of the trip happened off the conference schedule. I had been talking with Tejas Indulal Dhamecha on and off from Day 0 through Day 3. On the final day, the conference organized an excursion to Rudabai Stepwell in Adalaj, and we ended up exploring the whole stepwell together. Instead of just walking around taking photos, he told me about Gujarat's culture, why stepwells were built the way they were, and the history behind Rudabai Stepwell specifically. After four packed days of talks, posters, and career questions, slowing down to walk through that place was the best way to end the trip.

<figure>
<div class="pics">
<img src="/images/blogs/cods-2026/stepwell-1.jpg" alt="Selfie beside carved stone on the excursion" width="1050" height="1400" style="--r:0.750" loading="lazy">
<img src="/images/blogs/cods-2026/stepwell-2.jpg" alt="Selfie of three people on the excursion" width="1050" height="1400" style="--r:0.750" loading="lazy">
</div>
<figcaption>Rudabai Stepwell in Adalaj on the final-day excursion.</figcaption>
</figure>

---

Thanks to the CODS 2026 organizers, IKDD (ACM India), and Dhirubhai Ambani University for the Student Travel Grant, and for the accommodation and hospitality across all four days.

If we met at CODS, or if you work on VLMs or sign language translation, feel free to [reach out](mailto:aritraambudhdutta@gmail.com).