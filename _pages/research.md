---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

<div class="research-page">
<p>My research interests lie in analytical operations management, particularly <strong>stochastic modeling and sequential decision-making</strong>. I am interested in how operational systems evolve over time and how decisions interact with uncertainty and changing system states.</p>

<p>My work so far has focused on <strong>combinatorial optimization</strong> and the evaluation of LLM-based decisions and human response simulation. Through these projects, I have become increasingly interested in mathematical modeling: how a problem can be represented from different perspectives, and how the choice of representation affects the decisions we can study.</p>

<nav class="research-quick-links" aria-label="Research projects">
 <a href="#transportation">Transportation reallocation</a>
 <a href="#human-responses">Synthetic persona simulation</a>
 <a href="#routing">LLM vehicle routing</a>
</nav>
<h2>Research Interests</h2>
<div class="research-grid research-focus-grid">
  <section class="research-panel">
    <h3>Research Focus</h3>
    <ul><li>Sequential decision-making</li><li>Combinatorial optimization</li><li>Decision-making under uncertainty</li></ul>
  </section>
  <section class="research-panel">
    <h3>Methodological Interests</h3>
    <ul><li>Stochastic modeling</li><li>MDPs and dynamic programming</li><li>Optimization and matheuristics</li><li>Simulation and reinforcement learning</li></ul>
  </section>
  <section class="research-panel">
    <h3>Application Areas</h3>
    <ul><li>Supply chains and logistics</li><li>Inventory and pricing</li><li>Customer demand and retail operations</li></ul>
  </section>
</div>

<h2>Current Research</h2>

<article id="transportation" class="research-project research-primary">
  <h3>Transportation Volume Reallocation in Automotive Supply Chains</h3>
  <p class="research-meta">Research in progress with Seokgi Lee and Yuncheol Kang</p>
  <ul class="research-record">
    <li><strong>Principal Investigator:</strong> NRF Master’s Student Research Fellowship, Sep 2026–Aug 2027</li>
    <li><strong>Presented:</strong> INFORMS Annual Meeting, San Francisco, November 4, 2026; Spring Joint Conference of KORMS, KIIE, and KSS, Gyeongju, June 5, 2026</li>
    <li><strong>Academic service:</strong> Session Chair, “Freight Logistics Planning and Transportation Coordination” (Supply Chain), INFORMS Annual Meeting, November 4, 2026</li>
  </ul>
  <ul class="research-highlights" aria-label="Project highlights">
    <li><strong>Problem:</strong> Consolidate deliveries without changing the production schedule.</li>
    <li><strong>Approach:</strong> Simplified MILP initialization followed by MILP-based LNS.</li>
    <li><strong>Result:</strong> 13.8–41.5% lower total costs than the full MILP solved by Gurobi across all three item-volume settings of the largest tested instance, within six minutes.</li>
  </ul>
  <p class="research-short-perspective">Exploring an <strong>MDP formulation</strong> of this problem strengthened my interest in mathematical modeling and sequential decision-making, even though the final method uses MILP-based LNS.</p>
  <details class="research-expanded"><summary>Contribution, findings, and research perspective</summary>
  <dl>
    <dt>Problem</dt><dd>This project studies how deliveries can be consolidated to improve truck utilization while keeping the production schedule unchanged. Packing and timing decisions interact through transportation, unused capacity, holding, and other operating costs.</dd>
    <dt>My Contribution</dt><dd>I designed and implemented a two-stage matheuristic. A simplified MILP minimizes the unused truck capacity penalty to generate an initial feasible solution; MILP-based large neighborhood search then improves that solution under the full cost objective. I also developed and evaluated MCTS-based approaches, whose limitations informed the final framework, and conducted benchmarking experiments across problem sizes and item-volume settings. I independently developed and authored the NRF proposal that secured funding for this master’s thesis research.</dd>
    <dt>Findings</dt><dd>The framework achieved 13.8–41.5% lower total costs than the full MILP solved by Gurobi across all three item-volume settings of the largest tested instance under an equal six-minute computational budget.</dd>
  </dl>
  <div class="research-reflection">
    <h4>Research Perspective</h4>
    <p>One of the most intellectually engaging parts of this project was exploring an MDP formulation of the original optimization problem. Representing the problem through states, actions, and transitions led me to think more carefully about how decisions affect subsequent choices. Although the final solution method uses MILP-based LNS, this experience strengthened my interest in mathematical modeling and sequential decision-making. It also taught me to choose a method according to the structure of the problem rather than remain committed to an initial approach.</p>
  </div>
  </details>
</article>

<article id="human-responses" class="research-project research-secondary">
  <h3>LLM-Based Synthetic Persona Simulation</h3>
  <p class="research-meta">Ongoing research project · AI Applications Lab (AAPL)</p>
  <p>This project develops an <strong>LLM-based simulator using synthetic personas</strong> to model human responses and consumer behavior. It investigates whether these simulators are reliable enough to support sequential decisions such as promotion planning and pricing.</p>
  <p class="research-takeaway">My contributions focus on experimental evaluation and analysis: statistical testing, distributional comparisons, visualization, and synthesizing general findings across models, input configurations, and datasets.</p>
  <h4>Working Paper from This Project</h4>
  <p class="research-paper-title">“Beyond Averages: Evaluating LLMs on Human Survey Replication at the Distributional Level”</p>
  <p class="research-meta">With J. Moon, Y. Lah, Y. Han, and Y. Kang</p>
  <p class="jw-paper-links"><a href="https://arxiv.org/abs/2606.09013" target="_blank" rel="noopener">arXiv</a></p>
  <p class="research-takeaway"><strong>Average-level agreement can coexist with mismatches in response distributions and over-prediction of purchase.</strong></p>
  <details class="research-expanded"><summary>Evaluation and my contribution</summary>
    <p>I designed and ran experiments to evaluate consumer simulators across LLMs, persona and prompt configurations, and consumer-choice tasks.</p>
    <p>My analysis combined statistical hypothesis testing, distributional comparisons, and visualization. I synthesized the experimental results into general findings about where model behavior is consistent and where simulation fidelity remains limited.</p>
    <p>I also contributed to persona and prompt design. This experience developed my interest in how simulation fidelity affects the usefulness of a model for operational decisions.</p>
  </details>
</article>

<h2>Published Research</h2>

<article id="routing" class="research-project research-secondary">
  <h3>Prompt-Based Vehicle Routing with Large Language Models</h3>
  <p class="research-meta">With Daiki Min · Korean Management Science Review, 43(2), 29–47 (2026)</p>
  <p class="jw-paper-links"><a href="https://doi.org/10.7737/KMSR.2026.43.2.029" target="_blank" rel="noopener">Journal article / DOI</a></p>
  <p class="research-takeaway"><strong>Evaluating AI-generated routes against operational constraints.</strong></p>
  <details class="research-expanded"><summary>Study and my contribution</summary>
  <p>This study evaluates whether prompting LLMs can produce useful solutions for capacitated vehicle routing problems and vehicle routing problems with time windows. I designed and implemented zero-shot, meta-prompting, iterative improvement, and few-shot strategies, and conducted experiments on CVRP and VRPTW benchmarks. I evaluated feasibility, objective values, and route structure, identifying performance limits as problem size and constraint complexity increase.</p>
  <p>The project shaped my interest in assessing AI-generated decisions against explicit operational constraints and objectives, and in understanding where these tools can complement optimization.</p>
  </details>
</article>



<h2>Additional Research Experience</h2>
<article id="textile-collection" class="research-project research-secondary">
  <h3>Textile Collection Bin Placement Optimization</h3>
  <p>I supported a study on IoT-enabled textile recovery networks by <strong>formulating and solving a MILP</strong> to locate clothing collection bins in Seodaemun-gu, Seoul. The model maximizes expected collection volume subject to bin capacity and service-radius constraints.</p>
  <p>I identified and mapped optimal locations across scenarios with different numbers of bins and service radii.</p>
</article>

<h2>Selected Course Projects</h2>
<article class="research-project research-secondary">
  <h3>Spare Parts Inventory Management for Discontinued Products</h3>
  <p class="research-meta">Sequential Decision Making · Spring 2025 · Individual project</p>
  <p>I formulated a <strong>finite-horizon MDP</strong> for joint production quantity and production line shutdown decisions under uncertain spare parts demand, modeling time-dependent demand and trade-offs between profitability and service levels.</p>
</article>
<article class="research-project research-secondary">
  <h3>Policy Evaluation for Emergency Department Congestion</h3>
  <p class="research-meta">Applied Stochastic Models in Industrial Engineering · Spring 2026 · Team project</p>
  <p>Our team applied <strong>M/M/c queueing models</strong> to capacity and service improvement policies using public healthcare data. We compared alternatives through cost-effectiveness analysis, sensitivity analysis, and peak-demand stress tests.</p>
</article>

<h2>Future Research Interests</h2>
<p>I would like to study operational systems in which decisions affect future system states and must adapt to uncertain demand and changing conditions. Building on my experience in optimization and human response simulation, I hope to explore these problems through stochastic modeling, Markov decision processes, and simulation-based approaches.</p>
<p>I am particularly interested in <strong>inventory management, dynamic pricing, and retail operations.</strong> More broadly, I hope to understand how the structure of a system shapes effective decision policies, as well as which policies perform well.</p>
</div>
