---
layout: post
title: "Celoj en Matematika Logiko"
date: 2026-12-24
tags: [计划]
last_modified_at: 2026-12-24
---

<!--more-->

**Formula**:

***GenderIdentity(Subject, TransFemale) ∧ Goal(Subject, MMgmtBA) ∧ Prepare(Subject, CPA) ∧ CommonOverlap(PostgradCurriculum, CPA, TA) ∧ Prepare(Subject, TA)***

**Definitions**:
- Subject: the planning subject (the person making this plan)
- TransFemale: transgender female gender identity
- MMgmtBA: Master of Management in Business Administration (Accounting research direction)
- PostgradCurriculum: postgraduate curriculum of Master of Management in Business Administration
- CPA: Certified Public Accountant
- TA: Tax Advisor
- GenderIdentity(x,y): the gender identity of x is y
- Goal(x,y): y is the goal of x
- Prepare(x,y): x prepares to pursue y
- CommonOverlap(x,y,z): there exists a knowledge module covered by x, y, and z simultaneously
- CommonOverlap expansion: CommonOverlap(x,y,z) ≡ ∃k (KnowledgeModule(k) ∧ CoveredBy(k,x) ∧ CoveredBy(k,y) ∧ CoveredBy(k,z))
