---
layout: default
title: "How I Use AI // Protocol"
---

# How I Use AI

In accordance with DH 101 transparency standards, this protocol documents how generative AI tools were integrated into my workflow, how human versus machine contributions were verified, and the ethical boundaries I maintained throughout the semester.

## Tools & Workflow Boundaries

I used GitHub Copilot (via VS Code Chat) and conversational LLMs (ChatGPT/Claude) strictly as technical assistants and brainstorming partners—never as autonomous authors. My rule was simple: AI could help troubleshoot syntax, explain unfamiliar CSS/JS behaviors, or suggest structural options, while I retained full control over the core logic, visual architecture, and written reflections. Every AI-generated code snippet was manually reviewed, tested locally, and adapted to fit my repository's architecture.

## Concrete Examples of AI Output Verification & Correction

<details class="terminal-section" markdown="1">
<summary>VERIFICATION CASE FILES // EXPAND</summary>

1. **Layout & CSS Regression Debugging (VS Code Copilot):** While building the cyberdeck interface, AI repeatedly altered my global CSS grid and card alignment whenever I asked for minor component tweaks, breaking the visual consistency across pages. I had to reject several AI-generated style blocks, audit the CSS cascade manually using browser DevTools, and lock down my custom layout rules so that new components would not overwrite my design.
2. **Structural Logic in "Maker Dispatches":** When updating my weekly Maker Dispatches archive, the AI assistant failed to recognize that one week of the semester had no assigned activity. Instead of adjusting the timeline dynamically, it kept generating an empty placeholder card on the live grid. I manually intervened in the HTML/data structure to remove the blank container and preserve a clean, intentional user experience.

</details>


## Ethical Considerations, Bias & Course Frameworks

My approach to AI is grounded in critical scholarship studied in this course:

<details class="terminal-section" markdown="1">
<summary>ETHICS & COURSE FRAMEWORKS // EXPAND</summary>

- **Stochastic Parrots & Algorithmic Bias:** Drawing on Emily M. Bender, Timnit Gebru, Angelina McMillan-Major, and Shmargaret Shmitchell's *"On the Dangers of Stochastic Parrots,"* I treat LLMs as systems that stitch together linguistic patterns from massive training data without true comprehension—meaning they can confidently hallucinate facts or reproduce dominant cultural biases if left unchecked.
- **Material & Cognitive Costs:** Following Matt Ratto's *"Critical Making"* and Johnson & Salter's *"Critical Making in the Age of AI,"* I recognize that over-relying on AI flattens personal voice and erodes the learning process. Therefore, all reflective essays and critical arguments on this site were drafted and revised by me to ensure intellectual honesty.

</details>
