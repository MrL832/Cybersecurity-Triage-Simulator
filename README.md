# Cyber Triage Simulator (A GCSE Cybersecurity Interactive Learning Tool)

An interactive, single-page educational web app for **GCSE Computer Science** students. Learners play as a **Cybersecurity Analyst** and triage incident tickets by classifying each one as **[ATTACK]**, **[DAMAGE]**, or **[UNAUTHORISED ACCESS]**.

The simulator reinforces the GCSE definition of cybersecurity:

> Cybersecurity consists of the **processes, practices, and technologies** designed to protect **networks, computers, programs, and data** from **Attack**, **Damage**, and **Unauthorised Access**.

---

## Features

- **Modern retro-terminal UI (dark mode):** crisp borders, monospaced typography, neon accent colours.
- **Interactive incident triage:** large “drop-zone” category buttons for punchy, game-like input.
- **Dual mechanics:** classify by **clicking** buttons or using **drag-and-drop** onto a category.
- **Teletype/typing effect** for incoming incident tickets to simulate a live terminal feed.
- **Immediate feedback loop:** correct answers progress the shift; incorrect answers trigger a short reminder aligned to the definition.
- **Dynamic scoring/budget system:** earn **+£100** for correct classification, lose **-£50** for incorrect attempts.
- **Shift Complete summary overlay** to celebrate mastery and reinforce the learning objective.
- **Keyboard shortcuts:** press **1 / 2 / 3** for Attack / Damage / Unauthorised Access.

---

## GCSE Specification Mapping (What this teaches)

This project is designed to directly support the core cybersecurity learning objective:

- **Cybersecurity as “processes, practices, and technologies”:**
  - The app simulates a real-world **process** (triage) and a security **practice** (categorising incidents correctly).
  - It models how analysts use tools and procedures to respond to issues quickly and consistently.
- **Protecting “networks, computers, programs, and data” from:**
  - **Attack**: hostile attempts to break into, disrupt, or exploit systems (e.g., brute force, SQL injection, scanning, DoS).
  - **Damage**: harm to hardware or data (e.g., corruption, deletion, ransomware encryption).
  - **Unauthorised Access**: accessing/copying information without permission (e.g., stolen credentials, using an unattended logged-in machine).

In short: students practise recognising *why* cybersecurity exists by repeatedly applying the definition to realistic scenarios.

---

## How to Run Locally

No installation or build steps are required.

1. Download/clone the repository.
2. Open `cyber-triage-simulator.html` in a web browser.

---

## Deploy Instantly with GitHub Pages

GitHub Pages serves a site from an `index.html` file by default, so the easiest approach is to rename the simulator file:

1. Rename `cyber-triage-simulator.html` to `index.html`.
2. Commit and push to GitHub.
3. In GitHub: **Settings → Pages**
4. Under **Build and deployment**:
   - **Source:** “Deploy from a branch”
   - **Branch:** `main` (or `master`) and **Folder:** `/ (root)`
5. Save — GitHub will provide a public URL for your live site.

Tip: If you’d rather keep the filename, you can also create an `index.html` that links to (or redirects to) `cyber-triage-simulator.html`.

---

## Customisation

To edit the learning content, open the HTML file and modify the `incidents` array inside the `<script>` tag (each incident has `text` and `correctCategory`).

