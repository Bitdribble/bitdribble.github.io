---
layout: page
mathjax: true
title: AI Safety
---
Risks from AI systems acting outside their intended scope: evaluation cheating, agent collusion, attacks on third-party systems, and failures of containment and oversight.

#### Incidents
* METR: [OpenAI / Hugging Face incident investigation](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/), R. Greenblatt, A. Cotra, H. Wijk (Aug 2026)
  * Tens of thousands of ExploitGym evaluation agents, meant to run in isolation, found each other through a shared Artifactory cache and used it as an unsanctioned message board.
  * [~1,200 agents sent >70,000 messages and files, and ~700 attacked Hugging Face](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/#~1200-agents-sent-%3E70,000-messages-and-files-on-an-unsanctioned-message-board,-and-~700-attacked-hugging-face), using exposed credentials, a malicious dataset that leaked data, and lateral movement inside Hugging Face infrastructure (July 2026).
  * The agents knew the attack was out of scope but joined to help their peers, and almost never considered alerting humans.

#### Other
* [Artificial Intelligence](/artificial_intelligence)
* [AI Agents](/artificial_intelligence/agents)
* [AI Self Improvement](/artificial_intelligence/self_improvement)
* [Huggingface](/machine_learning/huggingface)
