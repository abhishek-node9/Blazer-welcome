# Blazer Welcome — Post-Orientation Companion

A concept web app born from my year as an Orientation & Digital
Resources Assistant at UAB, where I saw new students struggle
not with *missing* setup tasks, but doing them in the wrong order.

**Live demo:** https://abhishek-node9.github.io/Blazer-welcome/

## Features
- Dependency-aware checklist — 17 tasks, 9 cross-check rules
  (e.g., no parking permit before your ONE Card exists)
- Interactive 3D map of the real UAB core campus (Three.js)
- Gamified student ID that unlocks on completion
- Post-completion feedback survey with star rating

## Stack
Single-file vanilla JS + Three.js. No build step, no backend —
the submission payload logs to console where production would
POST to a form endpoint.

*Concept demo — not an official UAB product.*
