# CodeDNA
CodeDNA – Stop counting problems, start measuring growth.  CodeDNA analyses Codeforces profiles to identify strengths, weak concepts and skill gaps. It offers interactive analytics, personalised problem recommendations, concept-based learning roadmaps and progress tracking, helping students practise smarter and grow as competitive programmers.

1. Adaptive CP Mastery and Learning-Path Intelligence Engine

Problem Statement

Develop an intelligent competitive programming training platform that builds a continuously evolving model of a programmer's problem-solving abilities using historical practice and completed contest data. Unlike conventional recommendation systems that suggest problems based primarily on ratings or tags, the proposed platform must understand the relationships between competitive programming concepts, identify weaknesses in prerequisite knowledge, and determine why a learner struggles with particular problem types.

The system should combine performance analysis with a concept dependency graph to construct personalised, multi-stage learning paths. It must dynamically revise these paths as the programmer demonstrates improvement or continues to make mistakes.

The challenge is to create a platform that does not simply recommend more problems, but systematically develops a programmer's conceptual understanding, implementation ability, and independent problem- solving skills.

# CodeDNA

**Decode your weaknesses. Engineer your growth.**

CodeDNA is a competitive programming analytics and personalized learning platform that transforms public Codeforces activity into actionable learning insights. Rather than focusing exclusively on ratings or problem counts, it helps programmers identify potential knowledge gaps, practise strategically, and develop independent problem-solving skills.

## The problem

Competitive programmers can see their ratings and submission verdicts, but these statistics do not necessarily explain which concepts they should revisit or what to practise next. CodeDNA connects performance evidence with a structured learning roadmap.

## Features

| Feature | Description |
| --- | --- |
| Programmer DNA | Evidence-based topic proficiency estimates with confidence levels. |
| Concept Dependency Graph | Interactive visualization of concepts, prerequisites and suspected learning bottlenecks. |
| Mistake Fingerprint | Highlights recurring verdict patterns and self-reported mistakes without claiming to know their exact causes. |
| Personalized Practice | Recommends problems using topic proficiency, difficulty and previous attempts. |
| Learning Roadmap | Guides users through diagnosis, prerequisite repair, targeted practice, mixed practice and reassessment. |
| Socratic Mentor | Rule-based guiding questions that encourage independent reasoning rather than ready-made solutions. |
| Concept Quizzes | Tests foundational knowledge and contributes evidence to proficiency estimates. |
| Progress Analytics | Visualizes rating history, coding activity and changes in learning performance. |
| Reflections | Records practice outcomes and self-reported learning difficulties. |
| Theme Selection | Dark, Light and System appearance options. |

## How it works

1. Enter a public Codeforces handle, import compatible JSON data, or explore the synthetic demo.
2. Normalize submissions and group attempts by problem.
3. Estimate topic proficiency using available evidence, including solved problems, first-attempt success, difficulty, recent performance and logged practice.
4. Identify potential prerequisite gaps using the concept dependency graph.
5. Generate targeted practice recommendations and update learning insights as new evidence is recorded.

## Technology stack

- HTML5 — application structure
- CSS3 — responsive interface and theme styling
- Vanilla JavaScript — analytics, recommendations and interactions
- SVG — interactive visualizations
- Codeforces public API — profile, submission, rating and problem metadata
- LocalStorage — browser-based learning state

The standalone edition requires no package installation, API key or application server.

## Getting started

Clone the repository after it has been created:

```bash
git clone https://github.com/profile_name/CodeDNA.git
cd CodeDNA
```

Open `index.html` in a modern browser. If the original filename is retained, open `CODE__DNA.html` instead.

Alternatively, serve the folder locally with Python:

```bash
python -m http.server 8000
```

Visit `http://localhost:8000` and open the HTML file.

## Project structure

```text
CodeDNA/
├── index.html    # Self-contained application (rename CODE__DNA.html)
└── README.md     # Project documentation
```

## Data sources

CodeDNA uses the public [Codeforces API](https://codeforces.com/apiHelp), including `user.info`, `user.status`, `user.rating`, `contest.list` and `problemset.problems`.

## Contest integrity and responsible analytics

CodeDNA is designed as a learning companion, not an automated contest solver. Its mentor uses guiding questions, and practice recommendations exclude known active contests. Proficiency scores and suspected weaknesses are heuristic estimates, not definitive measurements of ability. Public submission verdicts alone cannot establish why a solution failed.

## Current limitations

- The uploaded standalone version requests up to 10,000 submissions per profile; it does not guarantee complete lifetime history.
- Live imports depend on network connectivity, browser cross-origin permissions and Codeforces API availability. Demo and JSON import provide alternatives.
- Some concepts, such as arrays, are inferred from related tags rather than exact official tags.
- Recommendations use a rated, mapped subset of the problem catalogue; some topics may have limited results.
- Contest status may be unavailable when API requests fail. The standalone edition does not provide server-enforced contest verification.
- Learning records are stored locally and may be lost if browser storage is cleared.
- The Socratic Mentor is rule-based, not an integrated generative AI model.

## Future scope

- Paginated lifetime submission imports and improved topic classification.
- Server-side caching and reliable contest-status verification.
- Expanded problem coverage and recommendation filters.
- Automated regression tests and cross-browser interaction testing.
- Optional account synchronization for learning records.

## Vision

**Stop counting problems. Start measuring growth.**

CodeDNA aims to help programmers understand how they learn, strengthen their foundations and become more confident, independent problem solvers.
