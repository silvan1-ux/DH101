---
title: "What Happens When a Bot Takes the Prompt?"
week: 9
make_number: 8
tags: ["generator", "Tracery", "creative coding", "curation", "startup culture"]
summary: "A rule-based pitch generator turns serious startup language into absurd combinations, then asks the visitor to curate the results."
---

# What Happens When a Bot Takes the Prompt?

<details>
<summary>Interactive artifact: startup pitch generator</summary>

<p>This interactive version of my Tracery generator creates startup pitches from the same kinds of random choices used in my project. Generate one pitch at a time or run a batch, then compare coherent ideas, happy accidents, and broken grammar.</p>

<div class="pitch-generator" data-pitch-generator>
  <div class="pitch-generator-controls">
    <button type="button" class="card-btn" data-pitch-single>Generate one pitch</button>
    <button type="button" class="cyber-btn primary" data-pitch-batch>Generate 20 pitches</button>
  </div>

  <div class="pitch-featured" aria-live="polite">
    <p class="pitch-label">LATEST PITCH</p>
    <p class="pitch-output" data-pitch-output>Ghostverse is the Spotify for New York pigeons, powered by blockchain. Our investors are thrilled.</p>
  </div>

  <div class="pitch-history" data-pitch-history hidden>
    <h3>Generated batch</h3>
    <ol data-pitch-list></ol>
  </div>

  <p class="pitch-status" data-pitch-status aria-live="polite">Ready to generate.</p>
</div>
</details>

<details>
<summary>The curated collection</summary>

<p>I generated 60 pitches and selected 7. These are the outputs that felt surprising but coherent, emotionally funny, locally recognizable, or especially effective at exposing startup hype.</p>

<ol class="curated-pitches">
  <li><strong>Naphub</strong> — the Airbnb for sleep-deprived programmers, powered by blockchain. <em>Investors are still waiting for the product.</em><span>Why it worked: programmer culture plus a closing line that sounds like a real startup update.</span></li>
  <li><strong>Ghostverse</strong> — the Spotify for New York pigeons, powered by blockchain. <em>Investors are thrilled.</em><span>Why it worked: absurd content delivered in a completely serious startup voice.</span></li>
  <li><strong>Snackoo</strong> — a marketplace for excuses for anxious cows, with artificial intelligence and a dog as CEO. <em>Already raised $2 million.</em><span>Why it worked: a happy accident that unexpectedly became a mini-story.</span></li>
  <li><strong>Zenverse</strong> — the Tinder for ghosts having a midlife crisis, powered by a very complicated spreadsheet. <em>Pre-revenue, but very optimistic.</em><span>Why it worked: emotional humor and a spreadsheet detail make the impossible claim feel almost real.</span></li>
  <li><strong>Finoo</strong> — the LinkedIn for Denison freshmen, powered by augmented reality. <em>Pre-revenue, but very optimistic.</em><span>Why it worked: a piece of local campus humor that makes the project personal.</span></li>
  <li><strong>Yeetstack</strong> — a hug subscription service for anxious cows, with artificial intelligence and zero employees. <em>A $1 billion valuation, no product yet.</em><span>Why it worked: maximum startup hype with almost nothing behind it.</span></li>
  <li><strong>Petora</strong> — the Airbnb for Denison freshmen, powered by a very complicated spreadsheet. <em>A $40 million valuation, no product yet.</em><span>Why it worked: the most believable pitch in the set creates tension by being almost plausible.</span></li>
</ol>
</details>

<details>
<summary>Process and rejected outputs</summary>

<p>I built the original generator in Tracery with 15 symbols, including <code>origin</code>, <code>pitch</code>, <code>company</code>, <code>product</code>, <code>target</code>, <code>tech</code>, <code>edge</code>, and <code>closer</code>. It combines one of two sentence structures:</p>

<ul>
  <li><strong>[Company]</strong> is the <strong>[famous startup]</strong> for <strong>[target]</strong>, powered by <strong>[tech]</strong>.</li>
  <li>Meet <strong>[Company]</strong>: <strong>[product]</strong> for <strong>[target]</strong>, with <strong>[tech]</strong> and <strong>[edge]</strong>.</li>
</ul>

<p>Company names combine random prefixes such as Pet, Nap, and Zen with suffixes such as ly, ify, hub, stack, or verse. I controlled the vocabulary and the rule structure, but not the random combinations. The original grammar was suggested and drafted with Claude, an AI assistant; I pasted it into Tracery, tested it, fixed the editor, and generated 20 outputs at a time before numbering 60 results in a Google Doc.</p>

<p><strong>Rejected examples:</strong> “three pizzas valuation” had a lowercase grammar bug, and double “for” phrases could make a sentence long and confusing. Outputs 7 and 8 were too similar because they both used Netflix for grandparents who invest in crypto. I rejected 53 outputs and kept 7 because the rejected outputs were repetitive or grammatically broken.</p>

<p><strong>Grading the randomness:</strong> my selection criteria were surprise, coherence, humor, happy accidents, and the tension between a serious startup tone and absurd content.</p>
</details>

<details>
<summary>Reflection and artist statement</summary>

<p>When a machine can generate endlessly, creativity moves from making to choosing. Tracery produced 60 pitches in a few clicks, but reading all of them and deciding which ones were worth keeping required judgment. My decisions were small but meaningful: I chose startup culture as the topic, included personal references such as Denison freshmen and sleep-deprived programmers, and selected outputs that had both surprise and coherence.</p>

<p>The best pitches work because the structure remains believable while the content becomes impossible. “Ghostverse is the Spotify for New York pigeons” gets its humor from that mismatch. A serious startup sentence is not usually read as comedy, but here the professional tone makes the ridiculous idea funnier.</p>

<p>I rejected some outputs because a bug is only funny once. I also noticed that company names and structures kept repeating. That repetition showed me when to stop: 60 outputs were enough to reveal the pattern.</p>

<p>Pure AI creativity would offer unlimited variation without deciding what matters. Pure human creativity would mean writing every pitch by hand. This project sits between the two: I wrote the rules and made the final choices, while the machine supplied combinations I would not have planned.</p>
</details>

<details>
<summary>Attribution and source</summary>

<p><strong>Tools used:</strong> Tracery, Claude, Google Docs, and JavaScript for this interactive version.</p>
<p><strong>AI attribution:</strong> Claude suggested the concept and drafted the first version of the Tracery grammar. I tested the system, fixed its implementation, selected the vocabulary, controlled the grammar structure, generated 60 outputs, and chose and rejected the results.</p>
<p><strong>Original project PDF:</strong> <a class="card-btn" href="{{ site.baseurl }}/assets/pdfs/Make%2008_%20Startup%20Pitch%20Generator%20-%20All%2060%20Outputs.pdf" target="_blank" rel="noopener noreferrer">Open the complete Make 8 PDF</a></p>
</details>
