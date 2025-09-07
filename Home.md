# Welcome to the QuicShell (qsh) Wiki

Welcome! 👋 This wiki is the **living notebook** of the qsh project.  
It’s where we capture **ideas, questions, working notes, and design intent** as the protocol and implementation evolve. Think of it as the whiteboard next to the codebase.

The goal: keep qsh’s development process open, transparent, and approachable — without cluttering the formal specification.

---

## What You’ll Find Here

- **Design Rationale & Intent**  
  Why certain decisions were made, trade-offs we considered, and the philosophy guiding qsh.

- **Working Documents**  
  Draft proposals, threat models, exploratory writeups, and diagrams that may or may not graduate into the formal spec.

- **Q&A / Clarifications**  
  Logs of questions that came up during development (e.g. “Do resumption tickets bind to IP?”) and the answers that resolved them.

- **Process & Roadmap Notes**  
  How we work: roadmap discussions, stage planning, release process, and testing strategies.

- **Background Reading**  
  References to crypto papers, QUIC resources, and SSH history that influenced qsh.

---

## What Belongs in `./docs`

The `./docs` folder inside the repo is for **formal, normative documentation** tied directly to the code and protocol:

- **SPEC.md** — the definitive wire protocol specification for qsh v1.  
- **ROADMAP.md** — the official staged development plan.  
- **README.md** — project overview, feature list, and quickstart.  
- **CLARIFICATIONS.md** — resolved Q&A and implementation notes folded back into the spec.

These are versioned, reviewed, and treated as part of the implementation contract. They describe **what qsh *is***.

---

## What Belongs in the Wiki

The wiki, by contrast, is for:

- Exploratory or **in-progress thinking**  
- Notes from conversations, design reviews, or experiments  
- **Intent and context** behind choices (the “why”)  
- **Process documentation** that doesn’t belong in the code repo  
- Ideas or proposals for **future extensions**

In short: the wiki captures the *story of building qsh*, while the repo’s `./docs` folder captures the *finished state*.

---

## Contributing to the Wiki

- Be informal: write in plain language.  
- Document reasoning and alternatives, not just outcomes.  
- Link back to the spec where appropriate.  
- Don’t worry about polish — this is where rough edges belong.  

If something in the wiki eventually matures into a stable design, we’ll promote it into `./docs`.

---

## Getting Started

- New here? Start with the [README](../blob/main/README.md) for a project overview.  
- Want to see the protocol? Check [SPEC.md](../blob/main/spec.md).  
- Curious about ongoing debates and decisions? Browse the wiki pages here.  

---

⚡ **qsh aims to be the secure, modern successor to SSH.**  
This wiki is where we make that vision real, one working note at a time.