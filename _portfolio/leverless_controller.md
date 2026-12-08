---
title: "Ergonomic Leverless Fighting Game Controller"
author_profile: true
date: 2026-12-07
excerpt: "Product Design, Ergonomics, QFD & TRIZ, SolidWorks CAD, Rapid Prototyping"
header:
  teaser: /assets/images/leverless/prototype-works-like.jpg
toc: true
toc_sticky: true
toc_label: "Design Process"
toc_icon: "gamepad"
---
<link rel="stylesheet" href="{{ site.url }}{{ site.baseurl }}/assets/css/leverless-portfolio.css">

Rotating a controller to straighten one wrist can put the other hand at an awkward angle. In ME 392M (Product Design, Development, and Prototyping) at The University of Texas at Austin, I used the wired 8BitDo All-Button Arcade Controller as the baseline for a semester redesign. I explored how much of the fit a player could change while keeping familiar inputs and a student-scale budget.

<div class="lc-meta-bar">
<div class="lc-meta-item"><strong>Course</strong>ME 392M, UT Austin</div>
<div class="lc-meta-item"><strong>Timeline</strong>Fall 2026</div>
<div class="lc-meta-item"><strong>Target Budget</strong>~$100</div>
<div class="lc-meta-item"><strong>Platform</strong>Wired USB PC / RP2040</div>
<div class="lc-meta-item"><strong>Baseline</strong>8BitDo Arcade Controller</div>
</div>

<figure class="lc-figure">
<img width="1431" height="1073" src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/prototype-works-like.jpg" alt="Works-like prototype of the leverless fighting game controller">
<figcaption class="lc-caption">The works-like prototype brings the direction and action buttons into a playable layout for checking reach, wrist posture, and input errors against the 8BitDo baseline.</figcaption>
</figure>

## 1. Mission Statement

<div class="lc-table-wrap" tabindex="0" role="region" aria-label="Worksheet element table">
<table class="lc-table">
<thead><tr><th scope="col">Worksheet element</th><th scope="col">Project definition</th></tr></thead>
<tbody>
<tr><th scope="row">Product description</th><td>A customizable leverless fighting game controller with a 3D-printed upper shell, angled button groups, palm supports, and optional buttons positioned for the individual player.</td></tr>
<tr><th scope="row">Key goals</th><td>Build and test a working prototype by semester end for about $100. Evaluate comfort and affordable customization by comparing wrist angles, discomfort ratings, input completion time, and error rate with the baseline. Commercial profit and market-share targets fall outside the project scope.</td></tr>
<tr><th scope="row">Primary market and lead users</th><td>Fighting game players who find standard leverless layouts uncomfortable or difficult to reach. Experienced leverless players and controller modders are prospective lead users.</td></tr>
<tr><th scope="row">Secondary market</th><td>Casual players transitioning from keyboards or gamepads, and players with different hand sizes or reach requirements.</td></tr>
<tr><th scope="row">Assumptions</th><td>Universal controller hardware and open-source firmware can deliver input delay comparable to existing products. A fitted layout can improve comfort without increasing input errors. Local players are available for interviews and testing.</td></tr>
<tr><th scope="row">Stakeholders</th><td>Fighting game players, test participants, the design team, the course instructor, component suppliers, fabrication staff, and tournament organizers.</td></tr>
<tr><th scope="row">Avenues for creative design</th><td>Vary button-group spacing and rotation, exchange finger layouts, add optional buttons, and support the palms for neutral wrist alignment. Parametric CAD lets replaceable upper panels share the base and electronics.</td></tr>
<tr><th scope="row">Scope limitations</th><td>Evaluation covers short user trials and basic fit and stiffness checks. Designing a PCB or firmware from scratch and obtaining formal tournament certification are outside the semester scope.</td></tr>
<tr><th scope="row">State of the art</th><td>The 8BitDo All-Button Arcade Controller is the baseline. Other reference designs include the Razer Kitsune, GuileKeys GK-18, and TIKITAKA M5. The M5’s split layout and enlarged thumb and pinky buttons address reach, while individually fitted layouts, interchangeable decks, and modular palm supports offer further room for adjustment.</td></tr>
</tbody>
</table>
</div>

## 2. Customer Needfinding

### Customer Needs Analysis (CNA & Context Scenario)

Green’s CNA follows the controller from its first fitting at a home desk to a quick setup at a shared club station.

<div class="lc-table-wrap" tabindex="0" role="region" aria-label="Context table">
<table class="lc-table">
<thead><tr><th scope="col">Context</th><th scope="col">Use scenario</th></tr></thead>
<tbody>
<tr><th scope="row">How</th><td>Players practice, play casual and ranked matches, and share controllers at clubs. They play 2–5 days per week for 30 minutes to 3 hours per session. They can spend 10–30 minutes on the first fit but expect daily setup to take only 1–2 minutes.</td></tr>
<tr><th scope="row">Where</th><td>Home desks, shared dorm rooms, and club or event stations call for both desk and lap use. Contact surfaces collect sweat and dust, loose parts can shift in a backpack, and button noise matters in shared rooms.</td></tr>
<tr><th scope="row">Who</th><td>Users range from novices to tournament players. They expect to spend $60–$150, replace worn components without soldering, and keep the controller for several years.</td></tr>
</tbody>
</table>
</div>

- **Comfort & Personal Fit** covers wrist alignment, finger reach, and the choice of palm support for desk or lap play.
- **Control & Interaction** covers accurate registration, a familiar starting position, and access to frequent actions under pressure.
- **Setup & Practical Ownership** covers repeatable fitting, quick connection, transport, cleaning, repair, and cost.

### Voice of Customer Interviews & Observations (n = 5)

<div class="lc-table-wrap" tabindex="0" role="region" aria-label="Player and controller table">
<table class="lc-table">
<thead><tr><th scope="col">Player and controller</th><th scope="col">Interview excerpt</th><th scope="col">Design need</th></tr></thead>
<tbody>
<tr><th scope="row">Alex Su<br>Competitive home player · 8BitDo Arcade Controller</th><td>“I want each button group turned a little differently; rotating the whole thing only helps one hand.”</td><td>Set left and right yaw independently, register directions precisely, and place the right-thumb input within reach.</td></tr>
<tr><th scope="row">Lawrence Luo<br>Casual beginner · Keyboard</th><td>“I lose my starting position when I stretch for that one.”</td><td>Shorten reaches for smaller hands, label controls by platform, and provide a default setup that is easy to understand and recover.</td></tr>
<tr><th scope="row">Vincent Zhu<br>Comfort-focused player · Xbox Controller</th><td>“I still feel that edge under my palm when I settle my hands down.”</td><td>Spread palm contact away from the edge, support neutral wrists, and let the thumb take frequent actions from the little finger.</td></tr>
<tr><th scope="row">Zixuan Cheng<br>Club event player · Razer Kitsune</th><td>“The low front stays out of my way... The two buttons for right little-finger are a bit hard to reach, especially under stress.”</td><td>Keep the palm rest optional, maintain lap stability as the legs move, reduce right-pinky reach, and keep event setup quick.</td></tr>
<tr><th scope="row">Xiao Hai<br>Tournament player · Customized Controller</th><td>“I like the tournament lock feature... I would love to change the switches and keycaps on this controller.”</td><td>Pack compactly, provide tournament lock and a rule-compliant key count, and allow switch and keycap swaps.</td></tr>
</tbody>
</table>
</div>

### Community Survey Results (n = 37)

<div class="lc-kpi-strip">
<div class="lc-kpi"><strong>22 / 37 (59.5%)</strong>noticed hand or wrist discomfort at least sometimes</div>
<div class="lc-kpi"><strong>27 / 37 (73.0%)</strong>ranked reliable input registration among their top three purchase factors</div>
<div class="lc-kpi"><strong>26 / 37 (70.3%)</strong>would consider an extra thumb or pinky control</div>
<div class="lc-kpi"><strong>20</strong>responses favored removable or adjustable palm support</div>
</div>

The purchase question allowed three picks per person. The supplied play-location breakdown totals 40 responses across its three groups, so that chart reports counts within each group.

<div class="lc-chart-grid">
<div class="lc-chart">
<h4>Primary controller (n = 37)</h4>
<div class="lc-bar-row"><span class="lc-bar-label">Leverless</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 35.14%"></span></span><span class="lc-bar-val">13</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Gamepad</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 27.03%"></span></span><span class="lc-bar-val">10</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Keyboard</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 24.32%"></span></span><span class="lc-bar-val">9</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Arcade stick</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 13.51%"></span></span><span class="lc-bar-val">5</span></div>
</div>
<div class="lc-chart">
<h4>Hand/wrist discomfort frequency (n = 37)</h4>
<div class="lc-bar-row"><span class="lc-bar-label">Sometimes</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 32.43%"></span></span><span class="lc-bar-val">12</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Rarely</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 24.32%"></span></span><span class="lc-bar-val">9</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Often</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 21.62%"></span></span><span class="lc-bar-val">8</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Never</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 16.22%"></span></span><span class="lc-bar-val">6</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Always</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 5.41%"></span></span><span class="lc-bar-val">2</span></div>
</div>
<div class="lc-chart">
<h4>Top three purchase factors (n = 37, three picks each)</h4>
<div class="lc-bar-row"><span class="lc-bar-label">Reliable inputs</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 72.97%"></span></span><span class="lc-bar-val">27</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Affordability</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 48.65%"></span></span><span class="lc-bar-val">18</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Comfortable posture</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 35.14%"></span></span><span class="lc-bar-val">13</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Easy reach</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 35.14%"></span></span><span class="lc-bar-val">13</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Portability</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 32.43%"></span></span><span class="lc-bar-val">12</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Simple setup</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 32.43%"></span></span><span class="lc-bar-val">12</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Repairability</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 29.73%"></span></span><span class="lc-bar-val">11</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Quiet operation</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 13.51%"></span></span><span class="lc-bar-val">5</span></div>
</div>
<div class="lc-chart">
<h4>Optional extra inputs (n = 37)</h4>
<p>RT = right thumb. LP = left pinky.</p>
<div class="lc-bar-row"><span class="lc-bar-label">Both RT &amp; LP</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 40.54%"></span></span><span class="lc-bar-val">15</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Right thumb only</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 27.03%"></span></span><span class="lc-bar-val">10</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Neither</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 21.62%"></span></span><span class="lc-bar-val">8</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Unsure</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 8.11%"></span></span><span class="lc-bar-val">3</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Left pinky only</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 2.70%"></span></span><span class="lc-bar-val">1</span></div>
</div>
<div class="lc-chart">
<h4>Hand support preference by play location</h4>
<p><strong>Desk</strong></p>
<div class="lc-bar-row"><span class="lc-bar-label">Removable</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 100.00%"></span></span><span class="lc-bar-val">12</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Fixed</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 58.33%"></span></span><span class="lc-bar-val">7</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">No support</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 8.33%"></span></span><span class="lc-bar-val">1</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Unsure</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 33.33%"></span></span><span class="lc-bar-val">4</span></div>
<p><strong>Lap</strong></p>
<div class="lc-bar-row"><span class="lc-bar-label">Removable</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill-alt" style="--lc-value: 33.33%"></span></span><span class="lc-bar-val">4</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Fixed</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill-alt" style="--lc-value: 0.00%"></span></span><span class="lc-bar-val">0</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">No support</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill-alt" style="--lc-value: 41.67%"></span></span><span class="lc-bar-val">5</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Unsure</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill-alt" style="--lc-value: 8.33%"></span></span><span class="lc-bar-val">1</span></div>
<p><strong>Both</strong></p>
<div class="lc-bar-row"><span class="lc-bar-label">Removable</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill-muted" style="--lc-value: 33.33%"></span></span><span class="lc-bar-val">4</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Fixed</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill-muted" style="--lc-value: 16.67%"></span></span><span class="lc-bar-val">2</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">No support</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill-muted" style="--lc-value: 0.00%"></span></span><span class="lc-bar-val">0</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Unsure</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill-muted" style="--lc-value: 0.00%"></span></span><span class="lc-bar-val">0</span></div>
</div>
<div class="lc-chart">
<h4>Maximum considered price (n = 37)</h4>
<div class="lc-bar-row"><span class="lc-bar-label">$60–100</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 32.43%"></span></span><span class="lc-bar-val">12</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Under $60</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 24.32%"></span></span><span class="lc-bar-val">9</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">$100–150</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 21.62%"></span></span><span class="lc-bar-val">8</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">$150+</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 13.51%"></span></span><span class="lc-bar-val">5</span></div>
<div class="lc-bar-row"><span class="lc-bar-label">Would not consider</span><span class="lc-bar-track" aria-hidden="true"><span class="lc-bar-fill" style="--lc-value: 8.11%"></span></span><span class="lc-bar-val">3</span></div>
</div>
</div>

## 3. User Persona

<article class="lc-persona">
<header><h3>Daniel Chen</h3><p>Male, age 25, single<br>Graduate student</p></header>
<div class="lc-grid-2">
<div><strong>Background</strong><p>Daniel has played Street Fighter 6 for three years using keyboards and leverless controllers. He plays on PC at his home desk about four days a week, alternating combo practice and ranked matches in two-hour sessions. He prefers wired USB, a stable panel fitted to his hands, and familiar button mappings. He occasionally packs the controller in his backpack for travel and club events.</p></div>
<div><strong>Motivations</strong><p>Daniel wants to compete confidently and execute practiced sequences consistently under match pressure. He wants a better fit that preserves his muscle memory so the controller never limits his play.</p></div>
<div><strong>Goals</strong><p>He wants fewer missed and accidental inputs at the same or faster execution speed, and a comfortable hand position throughout a two-hour session. After fitting the controller once, he wants to plug it in and check his inputs in under a minute.</p></div>
<div><strong>Frustrations</strong><p>Tightly spaced buttons cramp his fingers. Extra distance between buttons slows his reach, and missing a long press across the deck can cost him a round. His current layout angles his wrist uncomfortably outward, and lightweight controllers slide during intense matches.</p></div>
<div><strong>Needs and wants</strong><p>He needs button spacing and group angles fitted to his hands, smooth contact surfaces, and a parry button within reach of his left little finger. He wants an optional right-thumb button, accurate input registration, a secure USB connection, and a rigid panel that stays put. He also wants to replace buttons and cables and return to his original mapping.</p></div>
</div>
</article>

## 4. Black Box & Functional Models (Before and After Redesign)

### Black Box Model

<figure class="lc-figure">
<img width="522" height="332" src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/black-box-model.png" alt="Black box showing the energy and signals crossing the controller boundary">
<figcaption class="lc-caption">USB supplies electrical energy and each finger press supplies mechanical energy. Heat, sound, and vibration leave the enclosure. Button selections and their press, hold, and release timing become digital direction and action commands for the host.</figcaption>
</figure>

### Functional Model — Before Redesign (Baseline 8BitDo)

<figure class="lc-figure">
<img width="1100" height="480" src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/functional-model-before.svg" alt="Baseline flow from hand placement on a fixed plate through switch actuation to wired USB commands">
<figcaption class="lc-caption">The fixed plate couples both hands to one angle. A player may have to deviate one wrist, lift the palm to reach the bottom row, and cover two action buttons with the right little finger.</figcaption>
</figure>

### Functional Model — After Redesign (Ergonomic Modular Controller)

<figure class="lc-figure">
<img width="1100" height="540" src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/functional-model-after.svg" alt="Redesigned functional model showing deck fitting, independent palm alignment, auxiliary actuation, and RP2040 mapping">
<figcaption class="lc-caption">Locating tabs register a fitted deck on the common base. A keyed harness carries switch closures to the RP2040, which maps them to direction and action commands for the wired USB host.</figcaption>
</figure>

<div class="lc-card lc-card-accent">
<ol>
<li><strong>Fit the deck.</strong> Interchangeable hole patterns decouple the fit of each hand from the orientation of the enclosure.</li>
<li><strong>Set palm contact independently.</strong> Removable left and right pads take height and slope shims so the player can adjust either wrist.</li>
<li><strong>Redistribute action buttons.</strong> Dedicated left-pinky, right-index, and right-thumb positions reduce the right pinky’s assignment from two keys to one. The two headline reach targets are the left pinky and right thumb.</li>
<li><strong>Recover and lock the mapping.</strong> The programmable RP2040 supplies a familiar fallback and a tournament lockout for event use.</li>
</ol>
</div>

## 5. Full House of Quality (20 CNs × 20 ERs)

The semester’s 5×5 Mini House of Quality set five headline targets. These were wrist deviation ≤10°, two dedicated auxiliary controls, correct input completion time ≤95% of baseline, erroneous trials ≤5%, and five adjustable fit dimensions. The full matrix carries these into ER1–ER5 and adds requirements from the CNA, interviews, and survey, including what happens when a player packs, cleans, shares, or repairs the controller.

<figure class="lc-figure">
<img width="2000" height="480" src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/hoq-roof.png" alt="Mini House of Quality roof with negative trade-offs T1, T2, and T3 above the five headline targets">
<figcaption class="lc-caption">The Mini HoQ flags three potential conflicts. T1 pairs wrist alignment with execution speed, T2 pairs extra reachable controls with input errors, and T3 pairs input errors with the number of fit adjustments.</figcaption>
</figure>

<details class="lc-details">
<summary>Roof correlations and their design implications</summary>
<div class="lc-table-wrap" tabindex="0" role="region" aria-label="Engineering requirements table">
<table class="lc-table">
<thead><tr><th scope="col">Engineering requirements</th><th scope="col">Correlation</th><th scope="col">Design implication</th></tr></thead>
<tbody>
<tr><th scope="row">ER1 × ER3 · T1</th><td>Negative</td><td>A new wrist angle can slow a practiced motion while the player learns the fit. Time the same sequence at each setting.</td></tr>
<tr><th scope="row">ER2 × ER4 · T2</th><td>Negative</td><td>Another reachable button can also be struck accidentally. Check neighboring inputs during rapid transitions.</td></tr>
<tr><th scope="row">ER4 × ER5 · T3</th><td>Negative</td><td>More fit adjustments permit layouts that increase errors. Retain a known starting layout.</td></tr>
<tr><th scope="row">ER5 × ER13</th><td>Negative</td><td>More independent settings can lengthen the first fitting. Indexed positions give the player repeatable starting points.</td></tr>
<tr><th scope="row">ER6 × ER14</th><td>Negative</td><td>Tall palm supports increase packed thickness. Removable shims allow a flatter travel configuration.</td></tr>
<tr><th scope="row">ER8 × ER16</th><td>Positive</td><td>A stiffer deck can reduce vibration and shell rattle during a press.</td></tr>
<tr><th scope="row">ER10 × ER4</th><td>Positive</td><td>A narrower actuation-force tolerance can make neighboring buttons feel more consistent and reduce unintended presses.</td></tr>
<tr><th scope="row">ER17 × ER20</th><td>Negative</td><td>Sockets can shorten a no-solder swap while adding parts cost.</td></tr>
</tbody>
</table>
</div>
</details>

Customer-need weights run from 1 to 5. Each relationship is a design judgment. The symbols are **●** strong (9), **○** moderate (3), **△** weak (1), and blank (0). Arrows show the desired direction of change. **⦾** marks a nominal target. Competitive scores on the right are qualitative design estimates from 1 (poor fit) to 5 (strong fit). **Redesign \*** is the projected fit if the targets are met.

Absolute importance sums each relationship score multiplied by its customer-need weight. Relative importance is its share of the total across all 20 ERs, rounded to two decimals. Rank runs from highest to lowest absolute importance, with lower ER number breaking ties.

<div class="lc-hoq-wrap" role="region" aria-label="Full House of Quality, scroll horizontally for all requirements and competitive scores" tabindex="0">
<table class="lc-hoq-table">
<thead>
<tr><th scope="col">CN</th><th scope="col">Customer need</th><th scope="col">Weight</th><th scope="col" class="lc-er-head">ER1 · Wrist deviation from neutral</th><th scope="col" class="lc-er-head">ER2 · Dedicated reachable auxiliaries</th><th scope="col" class="lc-er-head">ER3 · Correct input completion time</th><th scope="col" class="lc-er-head">ER4 · Erroneous input trials</th><th scope="col" class="lc-er-head">ER5 · Adjustable fit dimensions</th><th scope="col" class="lc-er-head">ER6 · Palm support height/slope configs</th><th scope="col" class="lc-er-head">ER7 · Front-edge fillet radius</th><th scope="col" class="lc-er-head">ER8 · Deck deflection at 20 N</th><th scope="col" class="lc-er-head">ER9 · Base static friction coeff.</th><th scope="col" class="lc-er-head">ER10 · Switch actuation force tol.</th><th scope="col" class="lc-er-head">ER11 · Wired USB polling latency</th><th scope="col" class="lc-er-head">ER12 · Daily plug-and-check time</th><th scope="col" class="lc-er-head">ER13 · Initial fitting time</th><th scope="col" class="lc-er-head">ER14 · Packed enclosure thickness</th><th scope="col" class="lc-er-head">ER15 · Total controller mass</th><th scope="col" class="lc-er-head">ER16 · Peak button noise at 0.5 m</th><th scope="col" class="lc-er-head">ER17 · No-solder swap time</th><th scope="col" class="lc-er-head">ER18 · Seam / crevice depth</th><th scope="col" class="lc-er-head">ER19 · Tournament lock &amp; SOCD</th><th scope="col" class="lc-er-head">ER20 · Target unit BOM cost</th><th scope="col">8BitDo</th><th scope="col">Kitsune</th><th scope="col">GK-18</th><th scope="col">Redesign *</th></tr>
<tr><td></td><th scope="row">Direction of improvement</th><td></td><td>↓</td><td>⦾</td><td>↓</td><td>↓</td><td>⦾</td><td>↑</td><td>↑</td><td>↓</td><td>↑</td><td>↓</td><td>↓</td><td>↓</td><td>↓</td><td>↓</td><td>⦾</td><td>↓</td><td>↓</td><td>↓</td><td>↑</td><td>↓</td><td></td><td></td><td></td><td></td></tr>
<tr><td></td><th scope="row">Units</th><td></td><td>deg</td><td>#</td><td>% base</td><td>%</td><td>#</td><td>#</td><td>mm</td><td>mm</td><td>μ</td><td>±gf</td><td>ms</td><td>s</td><td>min</td><td>mm</td><td>g</td><td>dBA</td><td>min</td><td>mm</td><td>%</td><td>USD</td><td></td><td></td><td></td><td></td></tr>
<tr><td></td><th scope="row">Target values</th><td></td><td>≤10°</td><td>=2</td><td>≤95%</td><td>≤5%</td><td>=5</td><td>≥4</td><td>≥3.0</td><td>≤0.5</td><td>≥0.70</td><td>≤5</td><td>≤2.0</td><td>≤60</td><td>≤20</td><td>≤22</td><td>850±150</td><td>≤55</td><td>≤5</td><td>≤1.0</td><td>100%</td><td>≤$100</td><td></td><td></td><td></td><td></td></tr>
</thead>
<tbody>
<tr><th scope="row">CN1</th><td>Comfortable wrist &amp; forearm alignment</td><td>5</td><td class="lc-rel-9">●</td><td class="lc-rel-1">△</td><td></td><td></td><td class="lc-rel-9">●</td><td class="lc-rel-9">●</td><td class="lc-rel-3">○</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-bench">3</td><td class="lc-bench">3</td><td class="lc-bench">3</td><td class="lc-bench">5</td></tr>
<tr><th scope="row">CN2</th><td>Reach controls with left pinky &amp; right thumb</td><td>4</td><td class="lc-rel-3">○</td><td class="lc-rel-9">●</td><td class="lc-rel-3">○</td><td class="lc-rel-3">○</td><td class="lc-rel-9">●</td><td class="lc-rel-1">△</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-bench">3</td><td class="lc-bench">2</td><td class="lc-bench">3</td><td class="lc-bench">5</td></tr>
<tr><th scope="row">CN3</th><td>Execute moves quickly</td><td>5</td><td class="lc-rel-3">○</td><td class="lc-rel-3">○</td><td class="lc-rel-9">●</td><td class="lc-rel-3">○</td><td class="lc-rel-3">○</td><td></td><td></td><td></td><td></td><td class="lc-rel-3">○</td><td class="lc-rel-3">○</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-bench">4</td><td class="lc-bench">4</td><td class="lc-bench">4</td><td class="lc-bench">4</td></tr>
<tr><th scope="row">CN4</th><td>Avoid unintended or missed inputs</td><td>5</td><td></td><td class="lc-rel-3">○</td><td class="lc-rel-3">○</td><td class="lc-rel-9">●</td><td class="lc-rel-3">○</td><td></td><td></td><td class="lc-rel-1">△</td><td class="lc-rel-1">△</td><td class="lc-rel-9">●</td><td class="lc-rel-3">○</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-3">○</td><td></td><td class="lc-bench">4</td><td class="lc-bench">4</td><td class="lc-bench">4</td><td class="lc-bench">4</td></tr>
<tr><th scope="row">CN5</th><td>Fit layout to hand size &amp; posture</td><td>4</td><td class="lc-rel-9">●</td><td class="lc-rel-3">○</td><td></td><td></td><td class="lc-rel-9">●</td><td class="lc-rel-9">●</td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-3">○</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-bench">2</td><td class="lc-bench">2</td><td class="lc-bench">2</td><td class="lc-bench">5</td></tr>
<tr><th scope="row">CN6</th><td>Smooth, pressure-free contact &amp; optional palm support</td><td>4</td><td class="lc-rel-3">○</td><td></td><td></td><td></td><td class="lc-rel-3">○</td><td class="lc-rel-9">●</td><td class="lc-rel-9">●</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-3">○</td><td></td><td></td><td class="lc-bench">2</td><td class="lc-bench">3</td><td class="lc-bench">2</td><td class="lc-bench">5</td></tr>
<tr><th scope="row">CN7</th><td>Familiar, easy-to-learn starting layout &amp; fallback</td><td>4</td><td></td><td class="lc-rel-1">△</td><td class="lc-rel-3">○</td><td class="lc-rel-3">○</td><td class="lc-rel-3">○</td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-1">△</td><td class="lc-rel-3">○</td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-1">△</td><td></td><td class="lc-bench">4</td><td class="lc-bench">4</td><td class="lc-bench">4</td><td class="lc-bench">4</td></tr>
<tr><th scope="row">CN8</th><td>Stay stable on desk or lap without sliding/flexing</td><td>5</td><td></td><td></td><td></td><td class="lc-rel-1">△</td><td></td><td></td><td></td><td class="lc-rel-9">●</td><td class="lc-rel-9">●</td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-9">●</td><td></td><td></td><td></td><td></td><td></td><td class="lc-bench">4</td><td class="lc-bench">3</td><td class="lc-bench">4</td><td class="lc-bench">4</td></tr>
<tr><th scope="row">CN9</th><td>Retain &amp; recover fitted setup after transport/sharing</td><td>3</td><td></td><td></td><td></td><td></td><td class="lc-rel-3">○</td><td></td><td></td><td class="lc-rel-1">△</td><td></td><td></td><td></td><td class="lc-rel-3">○</td><td class="lc-rel-9">●</td><td class="lc-rel-1">△</td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-bench">3</td><td class="lc-bench">3</td><td class="lc-bench">3</td><td class="lc-bench">4</td></tr>
<tr><th scope="row">CN10</th><td>Quick daily connection &amp; check (&lt;1 min)</td><td>4</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-1">△</td><td class="lc-rel-9">●</td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-1">△</td><td></td><td class="lc-bench">4</td><td class="lc-bench">4</td><td class="lc-bench">4</td><td class="lc-bench">5</td></tr>
<tr><th scope="row">CN11</th><td>Reliable, low-latency wired connection</td><td>5</td><td></td><td></td><td class="lc-rel-1">△</td><td class="lc-rel-3">○</td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-9">●</td><td class="lc-rel-1">△</td><td></td><td></td><td></td><td></td><td class="lc-rel-1">△</td><td></td><td></td><td></td><td class="lc-bench">4</td><td class="lc-bench">4</td><td class="lc-bench">4</td><td class="lc-bench">5</td></tr>
<tr><th scope="row">CN12</th><td>Compact &amp; convenient to carry without losing parts</td><td>3</td><td></td><td></td><td></td><td></td><td class="lc-rel-1">△</td><td class="lc-rel-1">△</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-9">●</td><td class="lc-rel-9">●</td><td></td><td></td><td></td><td></td><td></td><td class="lc-bench">3</td><td class="lc-bench">5</td><td class="lc-bench">3</td><td class="lc-bench">4</td></tr>
<tr><th scope="row">CN13</th><td>Easy-to-clean buttons &amp; contact surfaces</td><td>3</td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-1">△</td><td class="lc-rel-3">○</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-1">△</td><td class="lc-rel-9">●</td><td></td><td></td><td class="lc-bench">3</td><td class="lc-bench">4</td><td class="lc-bench">3</td><td class="lc-bench">4</td></tr>
<tr><th scope="row">CN14</th><td>Safe contact surfaces, rounded edges &amp; protected wiring</td><td>4</td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-9">●</td><td class="lc-rel-3">○</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-1">△</td><td class="lc-rel-3">○</td><td></td><td></td><td class="lc-bench">4</td><td class="lc-bench">4</td><td class="lc-bench">4</td><td class="lc-bench">4</td></tr>
<tr><th scope="row">CN15</th><td>Durable for repeated intense play &amp; multi-year use</td><td>4</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-9">●</td><td></td><td class="lc-rel-3">○</td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-3">○</td><td class="lc-rel-1">△</td><td></td><td></td><td class="lc-bench">4</td><td class="lc-bench">4</td><td class="lc-bench">4</td><td class="lc-bench">4</td></tr>
<tr><th scope="row">CN16</th><td>Straightforward initial fitting with low effort</td><td>3</td><td></td><td></td><td></td><td></td><td class="lc-rel-3">○</td><td class="lc-rel-3">○</td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-1">△</td><td class="lc-rel-9">●</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-bench">3</td><td class="lc-bench">3</td><td class="lc-bench">3</td><td class="lc-bench">4</td></tr>
<tr><th scope="row">CN17</th><td>Clear platform compatibility &amp; tournament legality</td><td>4</td><td></td><td class="lc-rel-3">○</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-3">○</td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-9">●</td><td></td><td class="lc-bench">3</td><td class="lc-bench">4</td><td class="lc-bench">3</td><td class="lc-bench">4</td></tr>
<tr><th scope="row">CN18</th><td>Acceptable button noise without shell rattle</td><td>3</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-3">○</td><td></td><td class="lc-rel-1">△</td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-9">●</td><td></td><td></td><td></td><td></td><td class="lc-bench">3</td><td class="lc-bench">4</td><td class="lc-bench">3</td><td class="lc-bench">4</td></tr>
<tr><th scope="row">CN19</th><td>Repair &amp; swap switches/cables without soldering</td><td>4</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-9">●</td><td></td><td></td><td class="lc-rel-1">△</td><td class="lc-bench">3</td><td class="lc-bench">2</td><td class="lc-bench">3</td><td class="lc-bench">5</td></tr>
<tr><th scope="row">CN20</th><td>Affordable complete wired unit (~$60–$100)</td><td>4</td><td></td><td></td><td></td><td></td><td class="lc-rel-1">△</td><td class="lc-rel-1">△</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td class="lc-rel-1">△</td><td></td><td></td><td class="lc-rel-9">●</td><td class="lc-bench">4</td><td class="lc-bench">1</td><td class="lc-bench">4</td><td class="lc-bench">4</td></tr>
</tbody>
<tfoot>
<tr><td></td><th scope="row">Absolute Importance</th><td></td><td>120</td><td>99</td><td>89</td><td>104</td><td>196</td><td>140</td><td>96</td><td>110</td><td>50</td><td>75</td><td>79</td><td>69</td><td>78</td><td>30</td><td>72</td><td>27</td><td>64</td><td>55</td><td>59</td><td>40</td><td></td><td></td><td></td><td></td></tr>
<tr><td></td><th scope="row">Relative Importance (%)</th><td></td><td>7.26</td><td>5.99</td><td>5.39</td><td>6.30</td><td>11.86</td><td>8.47</td><td>5.81</td><td>6.66</td><td>3.03</td><td>4.54</td><td>4.78</td><td>4.18</td><td>4.72</td><td>1.82</td><td>4.36</td><td>1.63</td><td>3.87</td><td>3.33</td><td>3.57</td><td>2.42</td><td></td><td></td><td></td><td></td></tr>
<tr><td></td><th scope="row">Rank (1–20)</th><td></td><td>3</td><td>6</td><td>8</td><td>5</td><td>1</td><td>2</td><td>7</td><td>4</td><td>17</td><td>11</td><td>9</td><td>13</td><td>10</td><td>19</td><td>12</td><td>20</td><td>14</td><td>16</td><td>15</td><td>18</td><td></td><td></td><td></td><td></td></tr>
</tfoot>
</table>
</div>

## 6. Idea Generation

### Mind Mapping (56 Ideas across 8 Branches)

The 56 ideas followed eight branches. *Fit & Geometry*, *Finger Reach*, and *Hand Support* explored where the hands settle and how far each finger travels. *Input Accuracy* and *Speed & Feel* addressed what happens during a combo. *Adjust & Lock*, *Build & Service*, and *Fit & Test* explored how to capture a fit, reproduce it after a deck swap, and check it in play.

<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/mind-map.svg" alt="Mind map of 56 controller ideas grouped into eight design branches">
<figcaption class="lc-caption">The map connects player needs with mechanisms that can be tried separately, from changing a key center to locking an entire deck in place.</figcaption>
</figure>

### Design by Analogy

<div class="lc-table-wrap" tabindex="0" role="region" aria-label="Near- and distant-domain analogies">
<table class="lc-table">
<thead><tr><th scope="col">ID and source</th><th scope="col">Mechanism borrowed</th><th scope="col">Controller application</th></tr></thead>
<tbody>
<tr><th scope="row">N1 · Split ergonomic keyboard</th><td>Independent halves rotate to meet the forearms.</td><td>Rotate and index the movement and action pods independently.</td></tr>
<tr><th scope="row">N2 · Arcade fightstick faceplate</th><td>A removable plate carries controls on a shared body.</td><td>Swap Compact, Current, or Wide decks on one wired base.</td></tr>
<tr><th scope="row">N3 · Gaming mouse thumb cluster</th><td>A shaped side control admits a finger from one direction.</td><td>Give the concave right-thumb auxiliary an open rim facing the thumb.</td></tr>
<tr><th scope="row">N4 · Mechanical keyboard home keys</th><td>A tactile locator marks the home position.</td><td>Raise a small ridge on one action key so the player can re-center by touch.</td></tr>
<tr><th scope="row">N5 · Keyboard palm rest</th><td>A detachable front support changes contact height and area.</td><td>Give each hand a removable palm pad with height and slope shims.</td></tr>
<tr><th scope="row">D1 · Ski binding track</th><td>Indexed positions and a mechanical lock retain a setting.</td><td>Add position marks and a locking pin to each rotating pod.</td></tr>
<tr><th scope="row">D2 · Laboratory pipette stand</th><td>A shaped slot repeatedly locates a part.</td><td>Use keyed tabs to seat the deck before fastening it.</td></tr>
<tr><th scope="row">D3 · Aircraft cockpit panel</th><td>A partial guard intercepts a hand sweeping across neighboring controls.</td><td>Shield each auxiliary on the side facing the main buttons.</td></tr>
<tr><th scope="row">D4 · Tailor’s fitting pattern</th><td>A temporary pattern records body landmarks.</td><td>Mark relaxed fingertip centers on a removable template and transfer the coordinates to CAD.</td></tr>
<tr><th scope="row">D5 · Camera quick-release plate</th><td>A captive latch retains a removable plate.</td><td>Seat the palm support on a keyed dovetail and secure it with a captive underside screw.</td></tr>
</tbody>
</table>
</div>

### TRIZ / TIPS Contradiction Resolution

The three negative correlations in the Mini HoQ roof became TRIZ prompts. Each row pairs the parameter to improve with the one at risk, then applies three inventive principles to that specific conflict. [See the Mini HoQ roof]({{ site.url }}{{ site.baseurl }}/assets/images/leverless/hoq-roof.png).

<div class="lc-table-wrap" tabindex="0" role="region" aria-label="TRIZ contradictions and solution ideas">
<table class="lc-table">
<thead><tr><th scope="col">Roof trade-off</th><th scope="col">TRIZ parameters</th><th scope="col">Principles and solution ideas</th></tr></thead>
<tbody>
<tr><th scope="row">T1 · Wrist deviation vs. completion time</th><td>Improve #33 Ease of operation. Risk #25 Loss of time.</td><td><strong>T1a · #4 Asymmetry.</strong> Set each hand’s yaw independently while preserving local action-button spacing.<br><strong>T1b · #10 Preliminary action.</strong> Capture fingertip centers on a template and rehearse sequences before fabricating the play deck.<br><strong>T1c · #34 Discarding &amp; regenerating.</strong> Use a removable or retractable baseline key-center guide during transition practice.</td></tr>
<tr><th scope="row">T2 · Reachable controls vs. erroneous inputs</th><td>Improve #33 Ease of operation. Risk #27 Reliability.</td><td><strong>T2a · #17 New dimension.</strong> Recess the auxiliary cap and leave an open approach for the intended finger.<br><strong>T2b · #27 Cheap short-lived object.</strong> Snap in a low-cost replaceable guard collar that reuses the switch and deck.<br><strong>T2c · #40 Composite materials.</strong> Give a rigid guard a softer, textured lip so the finger can feel the zone boundary.</td></tr>
<tr><th scope="row">T3 · Adjustable fit vs. erroneous inputs</th><td>Improve #35 Adaptability/flexibility. Risk #27 Reliability.</td><td><strong>T3a · #35 Parameter changes.</strong> Compress an elastomer strip to take up lateral play under clamping. Hard stops carry the load.<br><strong>T3b · #13 Opposite solution.</strong> Keep the base stationary and move fitting guides, then transfer their positions to a rigid play deck.<br><strong>T3c · #24 Intermediary.</strong> Seat each pod in an indexed, keyed adapter before tightening.</td></tr>
</tbody>
</table>
</div>

### AI-Assisted C-Sketch & Labeled Concept Schematics

Five sheets circulated through four simulated designer roles. Each sheet started with one concept. In three successive passes, the next role revised the previous sketch, keeping changes visible from pass to pass.

**Sheet A · Interchangeable decks**

<div class="lc-grid-2">
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/csketch-a-initial.png" alt="Interchangeable deck sketch, Initial concept">
<figcaption class="lc-caption"><strong>Initial concept.</strong> A single removable blue-gray deck carries amber left-pinky and right-thumb auxiliaries.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/csketch-a-pass1.png" alt="Interchangeable deck sketch, Pass 1">
<figcaption class="lc-caption"><strong>Pass 1.</strong> Compact and Wide spare decks offer different reaches on the same base.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/csketch-a-pass2.png" alt="Interchangeable deck sketch, Pass 2">
<figcaption class="lc-caption"><strong>Pass 2.</strong> Asymmetric locating tabs orient the deck, and flush captive fasteners hold it down.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/csketch-a-pass3.png" alt="Interchangeable deck sketch, Pass 3">
<figcaption class="lc-caption"><strong>Pass 3.</strong> A two-piece keyed wiring harness lets the deck disconnect from the base.</figcaption>
</figure>
</div>

**Sheets B–E · Final pass industrial design renders**

<div class="lc-grid-2">
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/csketch-b-pass3.png" alt="Sheet B final render of Indexed Pivot Pods">
<figcaption class="lc-caption"><strong>B · Indexed Pivot Pods.</strong> Movement and action groups rotate separately to follow each forearm.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/csketch-c-pass3.png" alt="Sheet C final render of Removable Palm Shims">
<figcaption class="lc-caption"><strong>C · Removable Palm Shims.</strong> Left and right supports adjust independently of button position.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/csketch-d-pass3.png" alt="Sheet D final render of Guarded Auxiliary Controls">
<figcaption class="lc-caption"><strong>D · Guarded Auxiliary Controls.</strong> A partial collar protects each auxiliary from a sweep across the main row.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/csketch-e-pass3.png" alt="Sheet E final render of Template-Fitted Deck">
<figcaption class="lc-caption"><strong>E · Template-Fitted Deck.</strong> Fingertip marks define the hole pattern for an individual player.</figcaption>
</figure>
</div>

<details class="lc-details">
<summary>Five labeled engineering schematics, including the selected deck (A), palm support (C), and custom fitting path (E)</summary>
<div class="lc-grid-2">
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/concept-a-labeled.png" alt="Labeled engineering schematic for Interchangeable decks">
<figcaption class="lc-caption"><strong>A · Interchangeable decks.</strong> Locating tabs set orientation, four fasteners secure the deck, and the keyed harness reconnects its switches.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/concept-b-labeled.png" alt="Labeled engineering schematic for Indexed pivot pods">
<figcaption class="lc-caption"><strong>B · Indexed pivot pods.</strong> A position mark and mechanical lock let each pod return to a chosen yaw.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/concept-c-labeled.png" alt="Labeled engineering schematic for Removable palm shims">
<figcaption class="lc-caption"><strong>C · Removable palm shims.</strong> A keyed dovetail locates each pad. Flat shims set height, wedges set slope, and an underside retainer holds the assembly.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/concept-d-labeled.png" alt="Labeled engineering schematic for Guarded auxiliaries">
<figcaption class="lc-caption"><strong>D · Guarded auxiliaries.</strong> A replaceable collar shields the main-row side while leaving the intended finger an open approach.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/concept-e-labeled.png" alt="Labeled engineering schematic for Template-fitted deck">
<figcaption class="lc-caption"><strong>E · Template-fitted deck.</strong> A coordinate grid records relaxed fingertip centers for transfer into the CAD hole pattern.</figcaption>
</figure>
</div>
</details>

## 7. Concept Selection (Weighted Decision Matrix)

Each concept received a 1–5 rating on six criteria. Wrist alignment, speed, and avoidance of errors each carried a weight of 5. Reach, fit, and buildability each carried a weight of 4. Multiplying ratings by weights gives a maximum score of 135.

<div class="lc-table-wrap" tabindex="0" role="region" aria-label="Weighted concept selection">
<table class="lc-table">
<thead><tr><th scope="col">Concept</th><th scope="col">Wrist ×5</th><th scope="col">Reach ×4</th><th scope="col">Speed ×5</th><th scope="col">Errors ×5</th><th scope="col">Fit ×4</th><th scope="col">Build ×4</th><th scope="col">Total</th></tr></thead>
<tbody>
<tr><th scope="row">E · Template-fitted deck</th><td>5</td><td>5</td><td>4</td><td>4</td><td>5</td><td>3</td><td>117 / 135</td></tr>
<tr class="lc-row-selected"><th scope="row">A · Interchangeable decks<br><span class="lc-badge lc-badge-teal">Selected Architecture</span></th><td>4</td><td>5</td><td>4</td><td>4</td><td>4</td><td>5</td><td>116 / 135</td></tr>
<tr class="lc-row-selected"><th scope="row">C · Removable palm shims<br><span class="lc-badge lc-badge-teal">Integrated Support</span></th><td>4</td><td>4</td><td>5</td><td>5</td><td>2</td><td>5</td><td>114 / 135</td></tr>
<tr><th scope="row">D · Guarded auxiliaries</th><td>3</td><td>5</td><td>4</td><td>5</td><td>2</td><td>4</td><td>104 / 135</td></tr>
<tr><th scope="row">B · Indexed pivot pods</th><td>5</td><td>5</td><td>3</td><td>3</td><td>5</td><td>2</td><td>103 / 135</td></tr>
<tr class="lc-row-eliminated"><th scope="row">H · Fixed full contour shell<br><span class="lc-badge lc-badge-amber">Eliminated</span></th><td>4</td><td>4</td><td>3</td><td>4</td><td>1</td><td>4</td><td>91 / 135</td></tr>
<tr class="lc-row-eliminated"><th scope="row">F · Free-sliding button rails<br><span class="lc-badge lc-badge-amber">Eliminated</span></th><td>4</td><td>4</td><td>2</td><td>2</td><td>5</td><td>2</td><td>84 / 135</td></tr>
<tr class="lc-row-eliminated"><th scope="row">G · Oversized auxiliary caps<br><span class="lc-badge lc-badge-amber">Eliminated</span></th><td>2</td><td>4</td><td>3</td><td>2</td><td>1</td><td>5</td><td>75 / 135</td></tr>
</tbody>
</table>
</div>

<div class="lc-card lc-card-accent">
<p><strong>Build A, integrate C, retain E for custom fitting.</strong> The template-fitted deck earned 5/5 for fit and led by one point (117 to 116). A’s flat interchangeable deck scored 5/5 for buildability against E’s 3/5. One shared wired base made it practical to prototype immediately within the semester’s roughly $100 budget.</p>
<p>C earned 5/5 for speed, avoidance of errors, and buildability. Its removable shims let me test palm support while holding button geometry constant. A player who needs a closer fit can later use E’s template to make another deck for the same base.</p>
</div>

## 8. Preliminary Prototyping

<div class="lc-grid-2">
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/baseline-8bitdo.jpg" alt="8BitDo All-Button Arcade Controller">
<figcaption class="lc-caption"><strong>Baseline hardware.</strong> The 8BitDo’s fixed faceplate establishes the reference button positions.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/cad-alpha-solidworks.png" alt="SolidWorks assembly of the alpha controller">
<figcaption class="lc-caption"><strong>Alpha SolidWorks assembly.</strong> The fitted button layout sits in the clear acrylic cover above the 3D-printed housing, with the Raspberry Pi Pico tucked along the rear edge.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/cad-exploded-view.png" alt="SolidWorks exploded view showing keycaps, mechanical switches, acrylic cover, 3D-printed housing, and rear Raspberry Pi Pico with side connector blocks">
<figcaption class="lc-caption"><strong>Exploded SolidWorks view.</strong> Separates the keycaps, low-profile mechanical switches, four rear menu keys, acrylic top plate, 3D-printed base, and rear Pico assembly with horizontal pin-header blocks.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/prototype-internal-wiring.jpg" alt="Close-up of the Raspberry Pi Pico and ribbon wiring inside the clear acrylic cover">
<figcaption class="lc-caption"><strong>Internal wiring close-up.</strong> Ribbon cables terminate in no-solder DuPont headers along both sides of the Raspberry Pi Pico, held beneath a rear retaining bracket for quick service and rewiring.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/baseline-8bitdo-hands.jpg" alt="Hands in playing position on the 8BitDo baseline">
<figcaption class="lc-caption"><strong>Baseline posture.</strong> The standard hand position sets the starting point for comparing bottom-row reach and right little-finger use.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/prototype-works-like.jpg" alt="Assembled alpha with an acrylic deck and printed housing">
<figcaption class="lc-caption"><strong>Assembled works-like hardware.</strong> The laser-cut clear acrylic cover, 3D-printed frame, and wired Pico allow full gameplay testing on PC.</figcaption>
</figure>
</div>

I placed the button centers around my relaxed fingertips. Dedicated controls gave the left little finger, right index finger, and right thumb their own positions, while the right little finger dropped from two buttons on the 8BitDo to one. Using right-angle female headers and DuPont ribbon connectors on the rear-mounted Raspberry Pi Pico kept the prototype modular and serviceable without resoldering when adjusting switch wiring.

<div class="lc-card lc-card-warn">
<p><strong>Alpha bench findings.</strong> Wired PC input felt responsive during play. Hardware latency still needs an instrumented measurement. The wrist rest was unfinished, extended sessions left wipeable sweat marks on the clear acrylic, and minor burrs along the laser-cut edge needed smoothing or chamfering.</p>
</div>

## 9. User Feedback on Prototype

<div class="lc-table-wrap" tabindex="0" role="region" aria-label="Three preliminary user playtests">
<table class="lc-table">
<thead><tr><th scope="col">Playtest</th><th scope="col">Observed behavior</th><th scope="col">Player’s words</th><th scope="col">Interpretation and beta action</th></tr></thead>
<tbody>
<tr><th scope="row">User 1</th><td>Adapted to the added right-thumb and right-index controls, with occasional wrong presses during familiar sequences.</td><td>“The extra buttons are useful once I remember where they are.”</td><td>A new mapping takes practice. Preserve a familiar fallback so a player can recover a known sequence.</td></tr>
<tr><th scope="row">User 2</th><td>Shifted the whole right hand to reach the far buttons on the designer-fitted deck.</td><td>“The buttons near my thumb feel good, but the far ones make me move my whole hand.”</td><td>The designer’s reach did not generalize to smaller hands. Test Compact, Current, and Wide spacing on the same base.</td></tr>
<tr><th scope="row">User 3</th><td>Welcomed the single right little-finger action but repeatedly shifted near the unsupported front edge.</td><td>“My little finger has less to do, but I still want somewhere comfortable to rest my hands.”</td><td>Evaluate the reduced pinky demand separately from front-edge support. Add a removable palm pad and repeat the task with the same deck.</td></tr>
</tbody>
</table>
</div>

These sessions shaped three beta decisions. Keep the mapping reversible for User 1, change deck spacing for User 2, and let User 3 try palm support without moving a single button.

## 10. Final Prototypes ("Works-Like" & Industrial Design Target)

### "Works-Like" Proof of Concept & Street Fighter 6 Demo

<div class="lc-grid-2">
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/prototype-works-like.jpg" alt="Working wired controller with the fitted button layout">
<figcaption class="lc-caption"><strong>Works-like proof of concept.</strong> Assembled laser-cut acrylic deck, 3D-printed frame, and fitted switch cluster ready for live Street Fighter 6 play.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/prototype-internal-wiring.jpg" alt="Close-up of Raspberry Pi Pico and pluggable DuPont ribbon wiring">
<figcaption class="lc-caption"><strong>Modular electronics bay.</strong> Pluggable side headers on the Raspberry Pi Pico keep switch connections serviceable without soldering.</figcaption>
</figure>
</div>

The side-by-side Street Fighter 6 combo demonstration below compares resting hand posture, finger reach, and hand repositioning on the 8BitDo baseline versus the works-like prototype:

<div class="lc-video-embed">
<iframe src="https://www.youtube.com/embed/Na_JSe_6yZQ?si=tbgYFR7gCLlnha2g" title="Street Fighter 6 combo comparison: 8BitDo baseline vs. Leverless Controller works-like prototype" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

1. **Reduced right-hand repositioning.** Starting with the right hand resting on the top action row, the 8BitDo requires lifting the palm to reach the bottom row. In the same combo on the fitted prototype, the hand lifts visibly less and travels a shorter distance.
2. **Offloading the right little finger.** One mid-combo passage on the 8BitDo calls for *right ring → right little finger → right ring*. Mapping the middle press to the prototype’s dedicated **left little-finger** auxiliary lets the right ring finger stay in position for the next press.

### "Looks-Like" Industrial Design Direction (Planned Future Build)

A physical "looks-like" industrial design prototype has not been fabricated yet and is prioritized as a future work goal (Section 12). The concept renders below adapt my alpha prototype’s exact curved button layout into a finished interchangeable-deck system where each swappable upper deck integrates the **palm rest as one continuous molded or 3D-printed piece**—allowing players to customize keycap sizes, inter-key gaps, and palm-rest height or contour on one shared wired base:

<div class="lc-grid-2">
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/looks-like-interchangeable-decks.jpg" alt="Industrial design concept render showing the assembled wired controller with the alpha curved button layout and two spare one-piece interchangeable decks">
<figcaption class="lc-caption"><strong>Interchangeable one-piece deck family.</strong> The assembled matte dark-graphite wired base carries a flush slate-blue deck matching the alpha prototype’s curved button layout with an integrated contoured palm rest. Spare one-piece decks behind it illustrate customizable key sizes, inter-key spacing, and flat vs. sculpted palm-rest profiles.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/looks-like-palm-profiles.jpg" alt="Exploded three-quarter industrial design render showing the one-piece sculpted deck lifted above the shared wired base alongside flat and high-contour deck profiles">
<figcaption class="lc-caption"><strong>Shared wired base &amp; integrated palm-rest profiles.</strong> Lifting the one-piece sculpted deck reveals locating pins and a keyed quick-disconnect connector inside the shared base, while the side-by-side decks on the right compare a tall contoured palm rest with compact spacing against a slim flat deck with larger, wider-spaced keys.</figcaption>
</figure>
</div>

## 11. Plans for Beta Prototype (CAD & Modular Architecture)

A dedicated beta SolidWorks assembly has not yet been modeled; the exploded alpha SolidWorks assembly below serves as the structural starting point for transitioning into the modular Concept A + Concept C beta architecture.

<div class="lc-grid-3">
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/cad-exploded-view.png" alt="Exploded alpha SolidWorks assembly serving as the starting geometry for beta">
<figcaption class="lc-caption"><strong>Alpha exploded SolidWorks CAD.</strong> Shows the current switch stack, acrylic cover, 3D-printed base, and rear Pico header layout that will be adapted for beta modularity.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/concept-a-labeled.png" alt="Concept A schematic of the deck-to-base interface">
<figcaption class="lc-caption"><strong>Concept A.</strong> One fastener pattern, asymmetric locating tabs, and a keyed electrical harness serve all three deck sizes.</figcaption>
</figure>
<figure class="lc-figure">
<img src="{{ site.url }}{{ site.baseurl }}/assets/images/leverless/concept-c-labeled.png" alt="Concept C schematic of the palm pad mounting interface">
<figcaption class="lc-caption"><strong>Concept C.</strong> Removable palm pads use separate dovetail mounts so height and slope adjustments leave button centers fixed.</figcaption>
</figure>
</div>

### Interchangeable Deck Family (Concept A)

Laser-cut or 3D-print Compact, Current, and Wide decks with one four-fastener footprint. Asymmetric locating tabs index each deck in one orientation before fastening. A keyed disconnect harness lets all three decks share the wired RP2040 base.

### Modular Palm Support System (Concept C)

Mount independent left and right wipe-clean pads on keyed dovetail rails. Captive underside screws retain them. Stackable flat shims change height, angled wedges change slope, and removing both pads restores the no-support baseline.

### Ergonomic Finishing & Hardware Polish

Round the front contact edge to a radius of at least 3 mm, deburr the cut edges, and give the contact surface a matte finish. Add a strain-relieved recessed USB-C port, a tactile ridge on the home key, and high-friction rubber base pads for desk and lap play.

### Target Beta BOM (~$100 Student Budget)

<div class="lc-table-wrap" tabindex="0" role="region" aria-label="Estimated beta bill of materials">
<table class="lc-table">
<thead><tr><th scope="col">Component group</th><th scope="col">Estimated cost (USD)</th></tr></thead>
<tbody>
<tr><th scope="row">RP2040 microcontroller board</th><td>$5</td></tr>
<tr><th scope="row">Low-profile mechanical switches and keycaps</th><td>$28</td></tr>
<tr><th scope="row">3D-printed base, palm pads, and shims</th><td>$18</td></tr>
<tr><th scope="row">Three laser-cut acrylic or printed decks</th><td>$20</td></tr>
<tr><th scope="row">Keyed wiring harness and USB-C cable</th><td>$12</td></tr>
<tr><th scope="row">Captive fasteners, dovetail hardware, and non-slip feet</th><td>$12</td></tr>
<tr><th scope="row">Estimated total</th><td><strong>$95</strong></td></tr>
</tbody>
</table>
</div>

The estimated parts cost leaves $5 within the $100 student budget.

## 12. Future Work

### Physical "Looks-Like" Industrial Design Prototype

Fabricate a dedicated physical "looks-like" industrial design prototype to pair with the beta hardware build. Model and finish an opaque matte dark-graphite shared base paired with swappable, single-piece 3D-printed decks that integrate the sculpted palm rest seamlessly with the button plate (≥3 mm rounded front contact edge, flush corner fasteners, and customizable key sizes, inter-key gaps, and palm-rest heights/shapes)—translating the digital industrial design direction in Section 10 into a tactile, tournament-presentable housing while validating visual appeal and contact-surface comfort alongside players.

### Multi-Hand-Size Fit Study

Have players with small, medium, and large hands try the Compact, Current, and Wide decks. Record which controls they can reach while keeping their palms in the starting position. For players who still have to shift, evaluate Concept E by transferring their relaxed fingertip coordinates from the grid template to a custom deck and repeating the reach check.

### Factorial Palm-Support & Counterbalanced Performance Testing

On each fitted deck, test three support conditions with the same button geometry: no support, flat shims, and angled wedges. Give each participant standardized practice time and counterbalance the order of the 8BitDo and redesign trials. Record wrist deviation in degrees, a discomfort rating after each condition, correct combo completion time as a percentage of baseline, and the percentage of trials with an input error. Compare the results with the HoQ targets of ≤10° wrist deviation, ≤95% of baseline completion time, and ≤5% erroneous trials.

### Hardware & Tournament Ecosystem

Instrument the path from switch closure to the host’s USB input report to assess end-to-end latency against the ≤2 ms target. Evaluate PS5 and other console compatibility, then exercise the hardware tournament lockout and check simultaneous opposite cardinal direction (SOCD) handling against the intended event’s rules. Measure peak button noise at 0.5 m with and without damping against the ≤55 dBA target. Cycle switches, guard collars, and harness connectors through repeated swaps and check for looseness, wear, and intermittent inputs.
