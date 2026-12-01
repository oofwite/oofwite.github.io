---
layout: about
title: About
permalink: /
subtitle: LLM agents · Multi-agent systems · Structured data

profile:
  align: right
  image: yifang-chen.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>yc6990@nyu.edu<br><a href="/assets/pdf/yifang-chen-cv.pdf">CV (PDF)</a></p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: false # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

Hi! I am **Yifang (Mark) Chen (陈义方)**, a senior at [New York University Shanghai](https://shanghai.nyu.edu/), majoring in Computer Science with a minor in Mathematics.

I am currently a Research Assistant at the Data Intelligence and Reasoning Lab at NYU Shanghai, advised by Prof. [Qiaoyu Tan](https://qiaoyu-tan.github.io/index.html). I am also fortunate to be co-advised by Prof. [Jinyang Li](https://jinyangli.github.io/) on my research project.

> **I am applying to PhD programs for Fall 2027.** If my interests fit your group, feel free to [email me](mailto:yc6990@nyu.edu).

## Research Interests

I work on making **LLM agents both efficient and generalizable across open-ended tasks**. Static agent pipelines struggle because a single fixed strategy wastes compute on straightforward queries while falling short on harder problems. My work frames this challenge as dynamic resource allocation, studying how agents can learn to budget context, expertise, and effort per task and transfer that judgment to unseen domains.

- **Context (what evidence to read).** Selecting and structuring relevant evidence instead of feeding all raw inputs into the prompt. Building on [OMG-VLM](https://arxiv.org/abs/2607.19128), I study how multimodal and relational graph structure can serve as compact context, memory, or a retrieval tool so agents organize retrieved information and filter out noise.
- **Expertise (whose reasoning to apply).** Matching subproblems to specialist agents and knowing when collaboration genuinely pays off. Building on [GraphMAS](https://arxiv.org/abs/2609.39777), I study how graph-structured multi-agent systems assign roles, route subtasks, and coordinate reasoning while avoiding extra overhead on cases a single model can handle.
- **Effort (how much reasoning and tool use to spend).** Budgeting reasoning steps and tool calls in long-horizon, multi-turn tasks such as deep search. Using reinforcement learning from sparse, delayed feedback, I study how agents judge when gathered evidence is enough to answer, when to search further or change strategy, and how to evaluate allocation cost and reliability alongside final accuracy.

## Awards & Honors

- **2026 NYU Shanghai Recognition Award** (Top 88)
- **2025 Baosteel Outstanding Student Scholarship** (Top 2 across all majors and classes, ~0.25%)
- **2025 NYU Shanghai Recognition Award** (Top 75, ~4%)

<style>
  h2 a[href="/news/"],
  h2 a[href="/publications/"] {
    text-transform: capitalize;
  }

  /* align the photo with the name row instead of starting below the subtitle */
  @media (min-width: 768px) {
    .post .profile {
      margin-top: -6rem;
    }
  }
</style>
