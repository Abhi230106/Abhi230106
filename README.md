# Hi, I'm Abhiram

I'm a final-year B.Tech student in AI engineering at Amrita Vishwa Vidyapeetham (class of 2027), and I'm currently interning at Renee.ai.

Most of what I build deals with input that doesn't behave: degraded scans of Sanskrit text, numbers buried in engineering drawings, old code that needs modernizing, and agents that have to recover when their plan goes wrong.

## Featured

**EAOS (Enterprise Agent Orchestration System)** is my final-year project, built with Himesh and Mokshith. It coordinates 24 agents. An LLM drafts the plan, the plan gets checked, and if it fails the check we allow one repair before falling back to a rule-based planner. Work is routed with Thompson sampling across two copies of each agent, and every result is marked as either computed or AI-written so the two never get mixed up.

In our December 2026 evaluation on synthetic data, EAOS passed 167 of 170 detection checks, flagged 140 items with no false alarms, and handled all 5 faults we injected. The rule-based planner produced 24 of 24 expected plans, and a local Qwen2.5 7B planner matched 31 of 48 exactly. The code isn't public yet.

**[Multi-Agent Software Evolution System](https://github.com/Abhi230106/Multi-Agent-Software-Evolution-System)** walks the commit history of psf/requests, plans and applies AST refactors, then has Qwen2.5-Coder (run locally through Ollama) rewrite the code. 35 of 37 rewrites came back as valid, parseable Python. It also has a small VS Code extension that runs the pipeline.

## Research

**[Sanskrit word-level OCR](https://github.com/Abhi230106/Quantum-Enhanced-CRNN-for-Robust-Sanskrit-Word-Level-OCR).** I co-authored a paper published in Procedia Computer Science (Elsevier) and presented at FTNCT'08 in December 2025. We built a dataset of 32,084 word images covering 12,526 unique words, in clean and realistically distorted versions, and trained a CRNN (CNN, BiLSTM and CTC loss) on it. The model reaches about 1% character error rate on clean images and about 4.5% on distorted ones. We also tried a hybrid quantum-classical feature encoder built with PennyLane.

## Other projects

- [**Tolerance-AI**](https://github.com/Abhi230106/Tolerance-AI): reads dimensions and tolerances from an engineering drawing or a CSV, runs worst-case and RSS stack-up analysis, ranks which dimensions matter most, and suggests where to tighten or relax. Streamlit UI, with Excel and JSON reports.
- [**NetraBot RL**](https://github.com/Abhi230106/NetraBot): a team mini-project where a tabular Q-learning agent decides when to inspect, re-capture, pass or fail a part, compared against a fixed inspection routine in a simulated seat-cover inspection line.
- [**ML coursework**](https://github.com/Abhi230106/Machine-Learning): my semester 4 machine learning labs, ending in a project that predicts marks for student code from code embeddings.
- [**MovieFlex**](https://github.com/Abhi230106/2ndSemEndSemUID.github): a movie review website I built in plain HTML, CSS and JavaScript for a 2nd-semester UI design course.

## Tools I reach for

Python, Java, PyTorch, scikit-learn, OpenCV, PennyLane, Ollama with local models like Qwen2.5, pandas, Streamlit, and Git.

## Get in touch

The easiest way to reach me is on [LinkedIn](https://www.linkedin.com/in/abhiram-yv).

All my repos are all rights reserved for now, so please ask before reusing anything.
