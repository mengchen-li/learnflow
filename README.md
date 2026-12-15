<h1 align="center">Cogito</h1>

<p align="center"><b>I think, therefore I learn.</b><br>
An AI-assisted learning environment that asks learners to think before the AI explains.</p>

<p align="center">
  <a href="https://cogito-learn.vercel.app/"><b>Open the website</b></a> ·
  <a href="https://cogito-learn.vercel.app/#demo"><b>Go straight to the interactive demo</b></a> ·
  <a href="https://mengchen-li.github.io/assets/files/portfolio/cogito_idea_development_portfolio.pdf"><b>Read the design portfolio (PDF)</b></a>
</p>

| | |
|---|---|
| **Designer and developer** | Mengchen Li, M.S.Ed. student, University of Pennsylvania Graduate School of Education |
| **Course** | EDUC 6144 Learning Sciences: Past, Present, Future (Prof. Bodong Chen), Spring 2026 |
| **Type** | Working web prototype of a learning environment, built in three design iterations |
| **Built with** | React, Vite, the Claude API, deployed on Vercel |

![Cogito landing page](docs/images/landing.jpg)

## The design problem

Generative AI tutors usually answer at once. A learner feels the concept has become clear, yet the explaining, testing and connecting were done by the tool. Bastani and colleagues (2025, *PNAS*) found that high school students who practiced mathematics with an unrestricted GPT-4 tutor later scored lower on exams than students who never had access to it. The question behind Cogito is how an AI learning tool can protect the productive struggle that learning needs while still offering help when a learner is stuck.

Cogito answers with structure. Every lesson follows the same six-phase script, and the AI enters at set points in it, each time responding to what the learner has already said or done.

## The six-phase cycle

```mermaid
flowchart LR
    O["01 Orient<br/>intake profile"] --> P["02 Predict<br/>commit to a guess"]
    P --> I["03 Investigate<br/>edit and run code"]
    I --> R["04 Represent<br/>choose a lens"]
    R --> F["05 Reflect<br/>explain in own words"]
    F --> E["06 Extend<br/>transfer challenge"]
    E -. next concept .-> P
```

The demo lesson teaches the Python `for` loop. Each phase has its own cognitive purpose, and each design feature is tied to a source from the learning sciences.

| Phase | What the learner does | What the AI does | Design basis |
|---|---|---|---|
| **01 Orient** | Answers six short intake questions about experience, goals, preferred explanation style and what they do when stuck | Receives the answers as a learner profile and adjusts its tone and depth in later phases | Self-regulated learning (Järvelä et al., 2018) |
| **02 Predict** | Commits to a prediction of the code's output before seeing any answer, by choosing an option or writing one in their own words | Reads a free-text prediction and responds to the reasoning inside it | Productive failure (Kapur & Bielaczyc, 2012); intuitive knowledge as a resource (diSessa, 2022) |
| **03 Investigate** | Edits the code, runs variations and compares outputs in a sandbox | Waits behind a small tutor button until the learner asks | Inquiry in problem-based learning (Hmelo-Silver et al., 2018; de Jong et al., 2023) |
| **04 Represent** | Picks one of seven ways to see the concept, such as a trace table, an animation, an analogy or a concept map | | Multiple representations and the DeFT framework (Ainsworth, 2006) |
| **05 Reflect** | Compares the prediction with the result, then explains the loop in their own words | Asks one follow-up question that probes a gap in the explanation | Knowledge integration through critique and refinement (Linn et al., 2018) |
| **06 Extend** | Predicts the output of new code that uses `range()`, then sees where the concept sits in a map of related ideas | | Adaptive expertise and transfer (Hatano & Oura, 2003) |

The fixed order works as a script for an individual learner (Kollar et al., 2018). Predict brings out the learner's mental model, Investigate tests it, Represent and Reflect reorganize it, and Extend checks whether the new model transfers.

## A walk through the demo

<table>
  <tr>
    <td width="50%"><b>01 Orient.</b> A six-question intake builds the learner profile that the AI uses later.<br><img src="docs/images/orient.jpg" alt="Orient phase"></td>
    <td width="50%"><b>02 Predict.</b> The learner commits to a guess, runs the code, and gets feedback on the reasoning behind the guess.<br><img src="docs/images/predict.jpg" alt="Predict phase"></td>
  </tr>
  <tr>
    <td><b>03 Investigate.</b> A sandbox with code variations. The tutor mascot <code>{ &gt;_° }</code> appears only on request.<br><img src="docs/images/investigate.jpg" alt="Investigate phase"></td>
    <td><b>04 Represent.</b> Seven representations of the same idea. The trace table steps through the loop one variable change at a time.<br><img src="docs/images/represent.jpg" alt="Represent phase"></td>
  </tr>
  <tr>
    <td><b>05 Reflect.</b> The learner explains the concept in their own words and tags which representation helped most.<br><img src="docs/images/reflect.jpg" alt="Reflect phase"></td>
    <td><b>06 Extend.</b> A transfer challenge, a map of related concepts and an optional learning journal.<br><img src="docs/images/extend.jpg" alt="Extend phase"></td>
  </tr>
</table>

## How the design changed

Cogito went through three rounds of design, use and revision during the semester. The full record, with the course readings behind each change, is in the [design portfolio](https://mengchen-li.github.io/assets/files/portfolio/cogito_idea_development_portfolio.pdf).

| Round | Main change | What prompted it |
|---|---|---|
| 1 | A four-phase demo built around prediction before explanation | Productive failure research and the Bastani et al. (2025) field experiment |
| 2 | Orient and Extend added to make six phases, with a free-text prediction option and AI follow-up questions during reflection | Reading problem-based learning and inquiry research together as parts of one learning cycle |
| 3 | A redesigned landing page, clearer settings messages, a video walkthrough and a completion moment | Feedback from classmates who tried the prototype |

The prototype also raised design conjectures that could be tested in a future study, for example whether free-text predictions activate more prior knowledge than multiple-choice predictions.

## Trying the demo

Open [the interactive demo](https://cogito-learn.vercel.app/#demo) and choose the lesson **For Loops**. The whole six-phase lesson, including the multiple-choice predictions and their feedback, works without any setup.

The open-ended AI features, which analyze free-text predictions and reflections and power the tutor chat, call the Claude API. A visitor can add their own Anthropic API key through the gear icon. The key stays in that browser's local storage and is sent only to Anthropic.

To run the project locally:

```bash
npm install
npm run dev
```

## Repository contents

```
src/App.jsx    landing page: design philosophy, the six-phase cycle and its research basis
src/Demo.jsx   interactive lesson: the six phases, learner profile and AI calls
public/        video walkthrough used in the Represent phase
docs/images/   screenshots used in this README
```

## Next steps in the design

The current demo covers one concept. Planned directions include generating all six phases from material that a learner uploads, a learner profile that persists across sessions, and a teacher view of how students move through the cycle.

---

Designed and built by **Mengchen Li** · [Personal website](https://mengchen-li.github.io/) · mcli@upenn.edu
