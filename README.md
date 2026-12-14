<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/profile-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/profile-light.svg">
  <img src="assets/profile-light.svg" alt="Jeet Biswas — Python, AI, and software engineering" width="100%">
</picture>

# Jeet Biswas

**Python · Applied AI · Software engineering**

I build Python applications that connect documents, data, and model APIs to useful
interfaces. My work spans document extraction, hosted AI integrations, and
algorithm implementations, with an emphasis on clear behavior and testable code. I also prototype small
games in Unity.

[![Profile checks](https://github.com/jeet-biswas/jeet-biswas/actions/workflows/profile-checks.yml/badge.svg)](https://github.com/jeet-biswas/jeet-biswas/actions/workflows/profile-checks.yml)

[Email](mailto:jeetbiswas816@gmail.com) · [GitHub repositories](https://github.com/jeet-biswas?tab=repositories) · [Project index](docs/project-index.md)

[Selected work](#selected-work) · [Technical toolkit](#technical-toolkit) ·
[Engineering approach](#engineering-approach) · [Current focus](#current-focus) · [Connect](#connect)

## Selected work

[Browse the project index](docs/project-index.md) for implementation scope and source links.
Each write-up separates what is implemented from what is planned.

### Filewise — document extraction

**Merged contribution · Python · FastAPI · JavaScript**

Connected TXT, DOCX, and digital PDF extraction to a Drive-backed Chrome extension
through a local API. The contribution includes account-scoped text previews,
extraction status, and retries. Extraction has its own failure state, so a parser
error does not make a saved document look lost.

- Previews are tied to the connected account and document version.
- The same extractors also run as a standalone command-line JSON workflow.
- OCR, document classification, and semantic search are later stages.

[Project write-up](docs/projects/filewise.md) · [Upstream project](https://github.com/SiddharthaGanguli/multimodal-smart-file-organizer) · [Merged PR #20](https://github.com/SiddharthaGanguli/multimodal-smart-file-organizer/pull/20) · [Architecture](https://github.com/SiddharthaGanguli/multimodal-smart-file-organizer/blob/main/docs/architecture.md)

### DSA — algorithms and problem solving

**Learning library · Python · unittest**

[![DSA tests](https://github.com/jeet-biswas/DSA/actions/workflows/tests.yml/badge.svg)](https://github.com/jeet-biswas/DSA/actions/workflows/tests.yml)

Reusable implementations of binary search, prefix sums, hashing, two pointers,
sliding windows, sorting, stacks, and queues. The exercises make input assumptions,
complexity, and edge cases explicit.

Run from the DSA repository root with Python 3.11 or newer; no packages are needed:

```sh
python -m unittest discover -s tests -v
python -m examples.practice_demo
```

[Repository](https://github.com/jeet-biswas/DSA) · [Implementations](https://github.com/jeet-biswas/DSA/tree/master/algorithms) · [Study guide](docs/projects/dsa.md) · [Tests](https://github.com/jeet-biswas/DSA/tree/master/tests) · [Pattern notes](https://github.com/jeet-biswas/DSA/blob/master/docs/PATTERNS.md)

### JeetGPT — hosted AI chat

**Prototype · Streamlit · LangChain · Hugging Face**

A chat interface connected to the hosted `Meta-Llama-3-8B-Instruct` model, with
environment-based configuration and session history for display. The write-up covers the request
flow, current limitations, and next engineering steps.

- Each reply uses only the current message; earlier messages are shown, not sent.
- The project integrates an existing model and does not train one.

[Repository](https://github.com/jeet-biswas/chatbot) · [Application source](https://github.com/jeet-biswas/chatbot/blob/main/app.py) · [Implementation notes](docs/projects/chatbot.md)

<details>
<summary>More projects — array algorithms, computer vision, web foundations, Unity, and ML</summary>

Learning exercises and prototypes, described by what the source implements today.

| Project | Implemented scope | Source |
|---|---|---|
| Array patterns | 486 array algorithms in Python with [explanations](https://github.com/jeet-biswas/array-patterns-python/tree/main/notes), complexity notes, and 1458 deterministic tests. Written with AI assistance. | [array-patterns-python](https://github.com/jeet-biswas/array-patterns-python) |
| [Computer vision](docs/projects/computer-vision.md) | OpenCV notebook exercises using pretrained Haar cascade face detectors and bounding-box visualization; detection only, not recognition. | [face_detection](https://github.com/jeet-biswas/face_detection) |
| [ECG application foundation](docs/projects/ecg-foundation.md) | React/Firebase signup, login, password reset, and Google login, plus a FastAPI scaffold with SQLAlchemy user endpoints; model work is planned. | [ECG_analysis](https://github.com/jeet-biswas/ECG_analysis) |
| [Unity prototypes](docs/projects/unity.md) | C# exercises in movement, physics, collision handling, and game state: a three-lane endless runner with keyboard and swipe input, [Flappy Bird](https://github.com/jeet-biswas/flappy-bird-game-unity), [Roll a Ball](https://github.com/jeet-biswas/Roll-A-Ball), and a [car game](https://github.com/jeet-biswas/Unity-car-game). | [Endless-Runner-Game](https://github.com/jeet-biswas/Endless-Runner-Game) |
| [ML fundamentals](docs/projects/ml-fundamentals.md) | scikit-learn Perceptron experiments, decision regions, and Pandas exploration; no held-out evaluation yet. | [python](https://github.com/jeet-biswas/python) |

</details>

## Technical toolkit

Tools used across the [project collection](docs/project-index.md):

| Area | Technologies |
|---|---|
| Applications and APIs | Python, FastAPI, SQLAlchemy, Streamlit |
| AI integrations and experiments | LangChain, Hugging Face, scikit-learn, NumPy, Pandas |
| Computer vision and notebooks | OpenCV, Matplotlib, Jupyter |
| Web development | JavaScript, Chrome extensions, React, Vite, Firebase |
| Gameplay prototypes | C#, Unity |
| Development workflow | Git, GitHub Actions, Python unittest |

## Engineering approach

A working practice that newer projects follow more fully than early notebooks.

- **Define behavior:** make inputs, expected outputs, and failure states explicit.
- **Keep components testable:** separate parsing, application logic, and interface state.
- **Check the boundaries:** use small examples, reference solutions, and edge-case tests.
- **Preserve provenance:** record where data came from and which version was tested.
- **Review the result:** look at the actual output, retries, and status labels a user sees.
- **Document the evidence:** connect implementation claims to source, checks, and known limits.

[Engineering notes and examples](docs/engineering-workflow.md)

## Current focus

- **Document understanding:** extraction workflows, dataset preparation, and evaluation.
- **Reproducible experiments:** clear label definitions, grouped data splits, and traceable results.
  A document, its scan, and an edited copy belong in the same split.
- **Algorithm fluency:** reasoning about correctness and time/space tradeoffs through Python practice
  in [DSA](https://github.com/jeet-biswas/DSA) and [array patterns](https://github.com/jeet-biswas/array-patterns-python).

[Read my document data and evaluation notes](docs/data-quality.md) · [Filewise roadmap](https://github.com/SiddharthaGanguli/multimodal-smart-file-organizer/blob/main/TODO.md)

## Connect

For project questions or collaboration discussions, email
**[jeetbiswas816@gmail.com](mailto:jeetbiswas816@gmail.com)**.

Include the project link and what you would like to build or improve. For a bug
report, open an issue in the relevant repository with steps to reproduce it
and the behavior you expected. Please leave out tokens, credentials, and private data.

<details>
<summary>About this profile repository</summary>

The [project index](docs/project-index.md) is generated from reviewed metadata.
[Automated checks](https://github.com/jeet-biswas/jeet-biswas/actions/workflows/profile-checks.yml)
validate local links, image descriptions, and SVG assets. Regression tests cover
the link checker and the project catalog renderer. The tools use only the Python
standard library (3.11 or newer):

```sh
python -B scripts/render_catalog.py --check
python -B scripts/check_profile.py
python -B -m unittest discover -s tests -v
```

[Editing and validation guide](docs/profile-maintenance.md)

Last reviewed: December 2026.

</details>

[Back to top](#jeet-biswas)
