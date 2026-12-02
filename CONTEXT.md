# Project Context: DevOps Pipeline Presentation

## Overview

We have to deliver a **presentation about DevOps: a full DevSecOps pipeline** (CI/CD, industrialisation and automation of the software delivery process).

**Current status:** some parts of the plan below are already done in the presentation. **The rest of the plan must still be fulfilled.** Use the plan below as the reference structure (28 slides) and complete every missing part, in the same order and style as the existing slides.

> Language of the presentation: **French**.

## Attached documents (reference material)

Two documents are provided and attached alongside this file. **Read both before producing anything**:

1. **The presentation (existing slides):** shows what is already done. Use it to see which slides exist, and to match their style, tone, vocabulary, and layout.
2. **The rapport (project report):** the detailed written report of the project. Use it as the factual source for content (existing system, architecture, backlog, sprints, tools, security measures, results). Do not invent facts that the rapport already provides.

If the presentation and the rapport disagree, flag the difference and ask rather than choosing silently.

## Instructions for the assistant

- Start by reading the attached presentation and the attached rapport, and use them as your reference.
- Treat the plan below as the source of truth for structure and order; take factual content from the rapport.
- Check which slides/sections are already done (in the attached presentation and the Status section) and only produce what is missing.
- Keep consistency with the existing slides (tone, vocabulary, naming of sprints and tools).
- Every sprint follows the same 3-slide pattern (see section C).
- Security (OWASP Top 10) must appear in every sprint and in the final architecture.

## Plan

### A. Cadrage

1. Page de garde
2. Plan
3. Problématique et critique de l'existant
4. Solution proposée : pipeline CI/CD (industrialisation et automatisation)
5. Méthodologie : Agile, puis Scrum (pourquoi, points forts, problèmes résolus)
6. Démarche DevSecOps : OWASP Top 10 dans chaque sprint, avec la différence SAST (test statique) et DAST (test dynamique)

### B. Analyse et conception (Sprint 0)

7. Acteurs et use case général
8. Besoins fonctionnels
9. Besoins non fonctionnels, dont la sécurité
10. Backlog produit, réduit à 1 diapositive (les 3 pages complètes iraient en annexe)
11. Architecture générale et déploiement, corrigée

### C. Sprints

3 diapositives par sprint :
1. Backlog et tâches
2. Architecture et réalisation
3. Sécurité OWASP

| Slides | Sprint | Outil / thème |
|--------|--------|---------------|
| 12 à 14 | Sprint 1 | Git |
| 15 à 17 | Sprint 2 | Jenkins |
| 18 à 20 | Sprint 3.1 | SonarQube et tests |
| 21 à 23 | Sprint 3.2 | Nexus |

### D. Bilan

24. Architecture complète : ce qui tourne, ce qui reste, avec l'OWASP sur chaque outil
25. Prochaines étapes et roadmap (sprints 4 à 6, avec les dates)
26. Démonstration
27. Conclusion
28. Merci

## Status

> To be updated: mark each part as done or remaining. Everything not marked done must be completed.

- [ ] A. Cadrage (slides 1 to 6)
- [ ] B. Analyse et conception, Sprint 0 (slides 7 to 11)
- [ ] C. Sprint 1 : Git (slides 12 to 14)
- [ ] C. Sprint 2 : Jenkins (slides 15 to 17)
- [ ] C. Sprint 3.1 : SonarQube et tests (slides 18 to 20)
- [ ] C. Sprint 3.2 : Nexus (slides 21 to 23)
- [ ] D. Bilan (slides 24 to 28)
