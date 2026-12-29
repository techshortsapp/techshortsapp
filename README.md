> [!Note]
> This repo is not the official repo of TechShortsApp. To avoid exposing the business logic, ranking algorithm, and probabilistic mathematical calculation, both frontend and backend have been made private. This repo contains the public interface of TechShortsApp.

# TechShortsApp

> A credibility-first short-form learning platform for technical education.
>
> **We will never compete for your attention.**
> **We will compete to make your attention worthwhile.**

TechShortsApp is an experimental, invite-only research platform exploring a simple question:

**Can short educational videos be ranked using evidence of usefulness rather than popularity?**

Most short-video platforms optimize for engagement metrics such as views, likes, comments, and watch time. While these signals measure attention, they do not necessarily measure usefulness, credibility, or learning.

TechShortsApp investigates an alternative approach:

> Treat user interactions as uncertain evidence and continuously update confidence in content quality.

Short technical videos, ranked by evidence of usefulness — not virality.

---

## Why TechShortsApp?

Technical learners often consume educational content through short videos.

However, popularity is not the same as educational value.

A video may receive:

* Millions of views
* High watch time
* Strong engagement

while still being incomplete, misleading, or unhelpful.

TechShortsApp explores whether ranking systems can be designed around **confidence**, **evidence**, and **uncertainty** instead of pure engagement.

Technical content should not rise merely because it attracts attention.

---

## Core Research Question

**How should behavioral signals contribute to confidence in educational content quality under uncertainty?**

The project investigates:

* Which signals are meaningful evidence
* How much weight each signal should contribute
* How signal meaning changes depending on context
* How confidence should evolve as evidence accumulates

The ranking model is experimental and has not been empirically validated. Weights and decay assumptions are policy hypotheses, not established findings. Exact algorithm parameters are not publicly documented: the platform shows evidence and confidence states, not the real algorithm.

---

## Platform Features

### Short Technical Videos

Technical educational content only, across 15 domains, maximum 180 seconds per video:

* Software Engineering
* Artificial Intelligence
* Data Science
* Systems & Infrastructure
* Cybersecurity
* Hardware & Electronics
* Robotics & Automation
* Web & Mobile
* Cloud & DevOps
* Blockchain & Web3
* Product & Startups
* Engineering Math
* Finance
* Psychology
* Computer Networking

Registration is invite-only, with email-bound single-use invite codes. Request an invitation: gotechshortsapp@gmail.com


### Credibility-Oriented Ranking

Instead of relying solely on popularity, TechShortsApp estimates confidence from behavioral evidence. It does not claim to measure truth directly, and it does not present confidence intervals. Users see High / Low / Uncertain confidence states and an Evidence Report showing support, stability, uncertainty, and evidence units.

Behavioral evidence in the credibility estimate includes:

* Unique watched coverage (seeking alone does not count as watched coverage)
* Replay
* Bookmarks

Explicit feedback — Helpful, Follow, Like, and Dislike — carries no weight in the credibility posterior. Helpful is gated by real unique watched coverage, validated server-side, so marking a video helpful requires actually watching it.

Each signal represents a different type of evidence and carries different levels of uncertainty.

### Three Discovery Feeds

#### For You

Videos from domains you have interacted with, ordered by behavioral evidence. New users see emerging videos until the system learns their domains.

#### Most Trusted

High-confidence videos only, based on accumulated evidence. This feed can be empty. Most Trusted remains empty when no video qualifies — the platform will not fake certainty to fill a feed.

#### New & Emerging

Uncertain and recently uploaded content that has not yet accumulated sufficient evidence.

### QuickPlay, Search, and Posts

* QuickPlay shows videos you have not watched already, and it ends: reaching FEED COMPLETE means you are caught up.
* Search covers title, description, domain, and creator, with honest empty results when nothing matches.
* Posts support threaded discussions.
* Public profiles intentionally do not show follower, following, video, or post counts.

---

## Current Research Model

The ranking system is built around three components:

### 1. Estimated Quality

Evidence accumulated from user interactions.

### 2. Confidence

How certain the system is about that estimate.

More independent evidence generally increases confidence. Support can be high while confidence remains Uncertain — for example, when evidence comes from only one independent contributor, the system refuses to call it high-confidence yet.

### 3. Freshness

Information becomes stale over time, and different technical domains decay at different rates. Exact decay parameters are not publicly documented.

Uncertainty is shown, not hidden.

---

## Platform Commitment (V2.5.3)

> We will never compete for your attention.
> We will compete to make your attention worthwhile.

* **Respect for attention.** Increasing time spent is insufficient justification for a feature.
* **Respect for agency.** Learners retain control over what they explore, when they continue, and when they leave.
* **Evidence of usefulness.** Content discovery considers available evidence and its limitations.
* **Honest measurement.** Engagement metrics are never presented as proof of understanding or learning.
* **Accountability.** Future product decisions remain open to evaluation against this commitment, including decisions that improve growth or revenue.

A learner who finds what they need, understands it, and leaves after three minutes may represent a greater success than one who spends three hours scrolling.

---

## Research Papers

The platform serves as a living research project.

### Paper 1

**Engagement Is Not Evidence**

Investigates why common engagement metrics should not automatically be treated as indicators of content quality.

### Paper 2

**How Much Credibility Should Each Signal Contribute?**

Explores weighting behavioral signals under uncertainty.

### Paper 3 (In Progress)

**Contextual Interpretation of Behavioral Signals**

Studies how context changes the meaning of user interactions.

### Evidence of Learning (EoL v1.1)

Learning is a latent variable. We cannot observe it directly. We infer it from observable evidence, and those inferences carry uncertainty. Founder note: [Rethinking Evidence of Learning](https://medium.com/@nirajbuilds/rethinking-evidence-of-learning-bff94529abd7)

---

## Technology Stack

### Frontend

* Next.js
* React
* Tailwind CSS

### Backend

* Node.js
* Express.js

### Database

* MongoDB

### Authentication

* Firebase Authentication

### Storage

* Cloudflare R2

### Deployment

* Vercel
* Linode

---

## Current Status

### Version 2.5.3 — Platform Commitment (December 29, 2026)

Formalized the Platform Commitment on the app About page and documentation homepage. No changes to the credibility model, ranking algorithms, or historical evidence.

Recent releases:

* **V2.5.2** — Differentiated feeds (Most Trusted High-only, New & Emerging Uncertain/recent, For You domain-eligible with cold-start fallback), server-validated Helpful coverage gate, search, landing/invite CTA, privacy analytics disclosure.
* **V2.5.1** — Security, privacy, and reliability hardening; QA role excluded from learning evidence and analytics; single backend source of truth for confidence classification; Posts redesign with threaded discussions.
* **V2.5.0** — Measurement reliability: unique watched coverage from played intervals, replay as re-entry during playback, idempotent evidence delivery.

Implemented:

* Unique watched coverage, replay, and bookmark evidence
* Helpful gate by server-validated unique watched coverage (Helpful/Follow/Like/Dislike carry no posterior weight)
* Confidence-based ranking with High / Low / Uncertain states and Evidence Reports
* Domain-aware time decay
* Three differentiated discovery feeds, QuickPlay, and search
* Invite-only registration with email-bound single-use codes
* Moderation, creator profiles, video upload, posts with threaded discussions
* Documentation portal

Not yet available: in-app captions, in-app content reporting, formal appeals process, external developer API. Analytics (PostHog and Google Analytics) are disclosed on the app privacy page.

Current focus:

* Signal weighting research
* Context-aware signal interpretation
* Explainable ranking
* Cold-start credibility models
* Whether visible uncertainty makes attention worthwhile — tested in public, with founding users

---

## Philosophy

TechShortsApp does not attempt to determine truth.

Instead, it attempts to answer:

> Given the available evidence, how confident should we be that this content is useful?

The goal is not certainty.

The goal is better uncertainty management.

Evidence over engagement. Confidence over certainty. Experiment over performance.

---

## Documentation

Documentation:

https://docs.techshortsapp.com

Website:

https://www.techshortsapp.com

---

## Contact

Email:

[gotechshortsapp@gmail.com](mailto:gotechshortsapp@gmail.com)

Request an invitation by email. TechShortsApp is invite-only.

---

## License

MIT License

Use, modify, and build upon the project with attribution.

---

Built by developers, researchers, and curious learners exploring how credibility can be modeled under uncertainty.

— Building Systems Under Uncertainty
