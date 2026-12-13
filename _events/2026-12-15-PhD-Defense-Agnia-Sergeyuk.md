---
layout: event
title: "PhD Defense Agnia Sergeyuk: Human-Centered AI in Development Environments"
categories: [events, talk]
start: "17:30"
end: "19:00"
speaker: Agnia Sergeyuk
where: Hilbert Room and online
---

### PhD Defense

Agnia Sergeyuk, researcher at JetBrains and member of the [AI4SE] lab, will defend her PhD thesis, titled _Human-Centered AI in Development Environments_.

The defense will follow the new TU Delft protocol for a so-called _modest_ defense. This also means the defense will take place in the Computer Science building, Van Mourik Broekmanweg 6, Delft, Hilbert Room.

The defense can also be followed via MS Teams.

[ai4se]: https://se.ewi.tudelft.nl/ai4se/

The PhD committee consists of:

- Prof. dr. M.A. Storey, University of Victoria, Canada
- Dr. I. Ahmed, University of California, Irvine, USA
- Dr. K. Blincoe, University of Auckland, New Zealand
- Dr. E. Söderberg, Lund University, Sweden
- Prof. dr. ir. W.P. Brinkman, Delft University of Technology

The advisors are:

- Dr. Maliheh Izadi, TU Delft
- Prof. dr. Arie van Deursen, TU Delft

During the defense, the members from abroad will participate online.

### Thesis

The thesis and propositions are available in the TU Delft repository, at <https://research.tudelft.nl/en/publications/human-centered-ai-in-development-environments/>.

### Abstract

AI-powered coding assistants have rapidly become part of the software development landscape. These tools promise to accelerate routine tasks, reduce context switching, and free developers to focus on higher-level design decisions. Despite significant advances in model capabilities, adoption remains uneven. Developers cite lack of trust, inaccurate output, poor context awareness, and workflow disruption as barriers to sustained use. These concerns suggest that success depends not only on what models can do but also on how well their behavior fits the way developers actually work.
We still lack a comprehensive understanding of this fit. Existing research has explored individual aspects of AI-assisted development, yet few studies connect developer needs to concrete design decisions or examine how needs differ across user groups. As a result, we know little about which gaps between developer expectations and current tools are systematic, and which design choices might close them.

In this thesis, we study how to design AI assistance that aligns well with developer needs. We begin with a systematic literature review investigating existing research on AI within IDEs. We then establish the current state of adoption through a large-scale survey and two years of behavioral telemetry from professional developers. We identify unmet needs through interviews and assess their feasibility through a prediction market with industry practitioners. From these studies, two needs emerge as particularly underaddressed: proactive assistance and reliability communication. We test proactive AI through a five-day field deployment and investigate confidence calibration through large-scale analysis and design studies.

Our findings reveal that developers want AI to handle work they find tedious rather than difficult. Writing tests and documentation top the delegation list because developers find them unenjoyable. The gap between what developers want and what gets built is systematic: proactive features rank among top priorities across all user groups, yet practitioners consistently underestimate their feasibility. When we tested proactive assistance, timing proved decisive. Developers engaged with suggestions after completing tasks but dismissed mid-flow interruptions. This pattern points to a broader principle: effective AI assistance must adapt to individual developers rather than apply universal defaults. We see the same dynamic in confidence calibration, where personalized models that learn from individual interaction history restore predictive power. The thesis concludes with design implications for building human-centered AI in development environments.