# quiz-sasp 🧠

Interactive self-assessment test engine for SASP (Sostenibilidad Aplicada a los Sectores Productivos / Sustainability Applied to Productive Sectors).

This repository contains an original self-assessment platform and curated question set created by the repository owner with AI-assisted content generation, validation and refinement workflows.

Part of the DevQuiz-Hub ecosystem.

## 📚 Core Topics Covered

* **UD1 — Un futuro sostenible:**
  * Sustainability definitions and milestones: Brundtland Report (1987), Rio Earth Summit (1992, three pillars of sustainability), Kyoto Protocol (1997), Millennium Development Goals (MDGs, 8 goals adopted in 2000), COP21 Paris Agreement (2015, limiting global temperature rise below 2 °C and preferably 1.5 °C), and the 2030 Agenda / Sustainable Development Goals (SDGs, 17 goals and 169 targets; comprehensive, universal, ambitious, and participative), plus individual sustainable habits.
  * Linear economy (no concept of return) vs. circular economy (minimizing waste, keeping resources/materials in use, innovation, sharing/product-as-a-service, reuse and recycling, shifting consumer habits, and Eko-Rec recycling PET plastic waste).
  * Ellen MacArthur Foundation circular economy principles: eliminate waste and pollution, circulate products and materials via technical and biological cycles (butterfly diagram, composting), and regenerate nature (emulating natural systems, restoring ecosystems and biodiversity, and regenerative agriculture for soil health and lower emissions).

## 🛠️ Data Contract & Logic

This repository implements the standardized architecture of the organization:

* `sasp_questions.json`: Holds the structured question schema (`settings`, `questions` with `single_choice` format, explanatory justifications, and `meta` tags)
* `quiz.js`: Core asynchronous engine handling in-place shuffling, dynamic data fetching, and client-side state management
* `index.html`: Zero-dependency SPA frontend built with responsive modern CSS variables[cite: 4]

## 🚀 Live Demo

🔗 https://devquiz-hub.github.io/quiz-sasp/
