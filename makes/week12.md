---
title: "The 552-Ton Cloud"
week: 12
make_number: 11
tags: ["AI sustainability", "carbon emissions", "data centers", "visualization", "ethics"]
summary: "An interactive visualization makes the carbon cost of training and using AI visible through flights, households, trees, and 552 tons of carbon."
---

# The 552-Ton Cloud

<details open>
<summary>Artifact: make the cloud's weight visible</summary>

<p><em>The 552-Ton Cloud</em> turns the estimated 552 tons of CO₂ released during a GPT-3 training run into comparisons people can picture. The “cloud” is presented not as weightless infrastructure, but as a material system powered by electricity and dependent on extraction, cooling, chips, buildings, and waste.</p>

<div class="make11-embed">
  <iframe src="{{ site.baseurl }}/assets/html/make11-sustainability-ethics.html" title="The 552-Ton Cloud: interactive carbon footprint visualization" loading="lazy"></iframe>
</div>

<div class="map-text-alternative">
  <h3>Text alternative</h3>
  <p>The visualization compares 552 tons of CO₂ with 560 NYC–London passenger flights, 11.5 years of an average US household’s emissions, 26,286 tree-years of absorption, or 121,318,681 chatbot queries. An interactive grid represents 552 tons as 552 squares. The page also explains research sources, personal AI-use estimates, systemic responsibility, and the artist statement.</p>
</div>

<p><a class="card-btn" href="{{ site.baseurl }}/assets/html/make11-sustainability-ethics.html" target="_blank" rel="noopener noreferrer">Open the complete interactive Make 11</a></p>
</details>

<details>
<summary>My research</summary>

<p>I started from the figures in the course brief and checked the calculations. Dividing 552,000 kg of CO₂ by 986 kg for one NYC–London passenger flight gives about 560 flights. Dividing by approximately 21 kg absorbed by one tree per year gives about 26,000 tree-years. I also compared the 552 tons with 48 tons per year for an average US household.</p>

<p>Following Kate Crawford’s work, I treat these numbers as a floor rather than a complete environmental accounting. Training is only one part of a larger system that includes chip manufacturing, mineral extraction, data-center construction, cooling water, model operation, and electronic waste.</p>

<ul>
  <li><strong>552 tons:</strong> GPT-3 training estimate.</li>
  <li><strong>560 flights:</strong> 552,000 kg divided by 986 kg per passenger flight.</li>
  <li><strong>11.5 household-years:</strong> 552 tons divided by 48 tons per household-year.</li>
  <li><strong>26,286 tree-years:</strong> 552,000 kg divided by 21 kg absorbed per tree per year.</li>
  <li><strong>121,318,681 queries:</strong> 552 tons divided by an estimated 4.55 g of CO₂ per chatbot query.</li>
</ul>
</details>

<details>
<summary>Data sources and uncertainty</summary>

<p>My main data came from the course brief: GPT-3 training at about 552 tons of CO₂, about 4.55 g per ChatGPT query, about 48 tons per year for an average US household, and about 986 kg for one passenger on an NYC–London flight. I used Strubell, Ganesh and McCallum (2019), Patterson et al. (2021), Greenpeace’s <em>Click Clean</em> reports, and Kate Crawford’s <em>Atlas of AI</em> for context.</p>

<p>The figures contain significant uncertainty. Companies rarely publish model-specific inference energy, the grams-per-query estimate varies across studies, and the tree figure depends on species, age, and climate. Every number in the page is an estimate. The 552-ton estimate also covers training only and leaves out many costs outside that single calculation.</p>
</details>

<details>
<summary>Process and design choices</summary>

<p>I built a bar chart with Datawrapper and an interactive HTML grid that lets visitors switch between household emissions, flights, tree-years, and queries. I chose repeated visual forms so that an abstract measurement would become a series of concrete comparisons.</p>

<p>The 552 squares make each ton visible. The household view highlights 48 squares as one year of an average household’s emissions, while the flight view highlights each flight as a 986 kg unit. The query view does not animate single queries as if they were exact: it demonstrates the scale of 121 million estimates while preserving an on-page note that the per-query figure is contested.</p>

<p>The datawrapper bar chart and the HTML grid both expose the same underlying comparison: AI appears convenient and dematerialized in ordinary use, while its costs accumulate across infrastructure and at very large scales.</p>
</details>

<details>
<summary>Personal reflection and responsibility</summary>

<p>I use AI two or three times a day, mainly for class research and sometimes for questions outside school. At approximately 2.5 queries per day and 4.55 g per query, that could be about 11 g per day or 4 kg per year. This is a rough estimate, since a research session may involve many messages.</p>

<p>I can make my use more intentional. I would stop using AI for quick questions that an ordinary search can answer and avoid generating images or video just for fun. However, I would not give up AI for school research because it saves real time and I am studying for a career in technology. The largest concern is not my personal usage, but corporate use multiplied across millions of people and systems.</p>

<p>Individuals can ask schools and employers how much AI they use and what it costs. Systemic responsibility is more substantial: data centers need clean electricity, mandatory reporting of training and inference emissions, rules for water and siting, and standards for mining and electronic waste. Responsibility is therefore concentrated in the companies choosing the scale and the governments able to regulate them, while individuals still have the responsibility to ask questions about cost before new technologies are built.</p>
</details>

<details>
<summary>Artist statement</summary>

<p>What concerns me most is the cost I cannot see. When I ask a chatbot a question, the answer appears in seconds and feels free, so the carbon behind it never enters my decision. Crawford describes the cloud as a metaphor that hides a material reality, and this visualization tries to remove that hiding.</p>

<p>Turning 552 tons of CO₂ into 560 flights and 552 squares gives an abstract number a weight I can feel. What worries me is not my own two or three queries per day, which add up to about 4 kg per year. It is the same cost multiplied by millions of users, together with the mining, water, electricity, and electronic waste behind the systems.</p>

<p>AI can become more sustainable, but efficiency alone is not enough. Clean electricity, honest reporting, and a habit of asking whether a task needs a large model are all necessary. A more efficient system can still produce more total harm if its use expands faster than its efficiency gains.</p>
</details>

<details>
<summary>Attribution and sources</summary>

<p><strong>Tools used:</strong> HTML, JavaScript, Datawrapper, and an AI assistant that helped build the page and draft text.</p>

<p><strong>AI attribution:</strong> I used an AI assistant to help build the HTML page and organize the draft, as the assignment allowed. I reviewed the data, checked the calculations, and wrote the reflection from my own habits.</p>

<ul>
  <li>Crawford, Kate. <em>Atlas of AI</em>. Yale University Press, 2021.</li>
  <li>Patterson, David et al. “Carbon Emissions and Large Neural Network Training.” 2021.</li>
  <li>Strubell, Emma, Ananya Ganesh, and Andrew McCallum. “Energy and Policy Considerations for Deep Learning in NLP.” 2019.</li>
  <li>Greenpeace. <em>Click Clean</em> reports.</li>
  <li>Course brief: GPT-3 at approximately 552 tons of CO₂; 4.55 g per query; 48 tons per US household per year; 986 kg per NYC–London passenger flight.</li>
</ul>
</details>
