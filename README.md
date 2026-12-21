# Content Refresh Prioritization & Editorial Action Playbook

**Author:** Rafia Laeeq  
**Live Research Paper:** [https://rafialaeeq127.github.io/Flyrank-ML/](https://rafialaeeq127.github.io/Flyrank-ML/)  
**Portfolio:** [https://rafialaeeqportfolio.netlify.app](https://rafialaeeqportfolio.netlify.app)  
**Track:** FlyRank AI Internship — Machine Learning & AI Fluency  

---

## 1. What It Does & Who It's For

This project turns anonymized multi-site search performance data into a **human-reviewed Content Action Playbook**. Instead of flagging every aging article with a blunt 90-day staleness rule, it combines a Gradient Boosting classifier with demand-weighted ranking and explicit reason codes (`DECAY_HIGH_VALUE`, `LOW_CTR_TOP10`, `LIGHT_REFRESH`).

**Who it's for:**
- **SEO & Content Operations Teams** deciding where to spend limited weekly refresh hours.
- **ML Engineers & Reviewers** auditing how real-world validation (`GroupShuffleSplit`) and target-leakage checks reshape model claims into honest decision support.

---

## 2. Simple Architecture Sketch

```text
  Anonymized Search Metrics (90d impressions/clicks, 30d sessions, recency, avg position)
                                       │
                                       ▼
        ┌────────────────────────────────────────────────────────────┐
        │  w05_model.ipynb   ──►  Baseline Heuristic vs. GBDT Model  │
        │  w06_validation_audit.ipynb ──► Client-Grouped Split Audit │
        └────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
        ┌────────────────────────────────────────────────────────────┐
        │  w07_action_playbook.ipynb                                 │
        │   • priority_score = model_score × log1p(impressions_90d)  │
        │   • Archetype → Action Mapping + Mandatory Human Review    │
        └────────────────────────────────────────────────────────────┘
                                       │
                     ┌─────────────────┴─────────────────┐
                     ▼                                   ▼
   work/outputs/w07_ranked_action_queue.csv    work/outputs/w07_action_distribution.png
                                       │
                                       ▼
            Deployed Research Paper (GitHub Pages: docs/index.html)
