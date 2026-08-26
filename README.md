# Active Timeline Completion (ATC)

**Active Timeline Completion (ATC)** is an iterative framework for **open-domain Timeline Summarization (TLS)** that actively identifies and completes missing events in an evolving timeline.

Existing TLS systems mainly summarize events from an initially retrieved document set, which can leave important causal transitions or event elements uncovered. ATC addresses this limitation by reformulating timeline construction as a **question-driven evidence acquisition process**. Given the current timeline, ATC identifies potential narrative gaps, converts them into explicit information-seeking questions, retrieves additional target-specific evidence, and verifies candidate events before incorporating them into the timeline.

<p align="center">
  <img src="pic/framework.pdf" width="95%">
</p>

At each iteration, ATC follows three main steps:

1. **Gap Discovery** — analyzes the current timeline and identifies missing causal or element-level information.
2. **Active Evidence Acquisition** — transforms identified gaps into retrieval questions and search queries to obtain complementary evidence.
3. **Candidate Verification and Timeline Update** — verifies whether retrieved candidate events meaningfully address the identified gaps before updating the working timeline.

Through iterative gap discovery and targeted retrieval, ATC moves beyond passive document summarization and enables **gap-aware timeline completion**, where new evidence is introduced specifically to resolve deficiencies in the current event narrative.

> **Code and resources are being organized and will be released in this repository.**
