# PROJECT_BLUEPRINT.md
# Trace Me If You Can: Digital Footprint Simulator

> Project status: **Designed**  
> Blueprint version: 1.0  
> Target platform: Google AI Studio — Build Mode  
> Primary deliverable: a single-file, offline-capable web game (`index.html`)

---

## 1. Project Goal

Create an interactive mystery and survival simulation game for first-year university students in GE103. The game teaches students to recognize and reason about **Active and Passive Digital Footprints** through ten short, realistic online-life scenarios.

Players make one irreversible decision per mission. Their choices affect safety, exposure, reputation, streaks, and the evidence collected. At the end, the game generates a dramatic but explicitly fictional **“5 Years Later” dossier** based on the player's in-game decisions.

The experience should be engaging and tense without becoming confusing, overly technical, or unnecessarily complex.

### Success criteria

- A first-year student can understand the interface without cybersecurity knowledge.
- A complete playthrough takes approximately 3–5 minutes.
- The game works on mobile and desktop without installation or an account.
- The game can run offline after the page has loaded, except optional online font loading.
- Every score change and future-dossier conclusion is traceable to the player's actual in-game choices.
- No real personal data is required or transmitted.

## 2. Target Users and Play Mode

- **Audience:** first-year students from any faculty; no coding or cybersecurity background assumed.
- **Primary mode:** individual play on the student's own phone or computer.
- **Secondary use:** the instructor may demonstrate the game on a classroom projector using the same individual-play flow.
- **Language:** Thai throughout the game, except established feature names, technical terms, and status labels such as Digital Footprint, Active/Passive, OSINT, Context Collapse, Trace Alert, Smart Streak, Dossier, ESCAPED!, and TRACED!.
- **Play time:** approximately 3–5 minutes.

## 3. Product Scope

### MUST HAVE — Version 1

1. Start screen with game title, short GE103 introduction, Agent selection, Codename input, and Start Mission button.
2. Three selectable Agent archetypes:
   - Midnight Scroller
   - Cafe & Vibe Creator
   - Giveaway Hunter
3. Codename warning for likely personal identifiers. The app must explain that offline pattern checks cannot verify a person's real identity. Warn on suspicious patterns such as long student-ID-like digit strings; do not claim to identify real names.
4. Ten ordered missions, each containing:
   - A realistic simulated post, chat, app screen, form, or online event.
   - Contextual clues.
   - An optional Scan Clue interaction.
   - Three decision options.
   - One locked decision per mission; no retry or answer change after submission.
   - Immediate result, score impact, concise explanation, and evidence tag(s).
5. Progressive difficulty:
   - Missions 1–3: Awareness
   - Missions 4–6: Investigation
   - Missions 7–9: Advanced Threat / Plot Twist
   - Mission 10: Final Survival
6. Game HUD with mission progress, Smart Streak, Ghost/Safety Score, Exposure Risk, Reputation, sound toggle, and restart control.
7. Evidence Locker containing trace tags and concise descriptions of information exposed by the player's choices.
8. Scoring engine with bounded values (0–100), streak handling, trace count, and final rank.
9. Dramatic “5 Years Later” Dossier based only on the player's accumulated in-game evidence and decisions. It must be framed as a fictional simulation, not a real prediction.
10. Four final ranks:
    - Phantom Architect: 85–100
    - Sharp Observer: 65–84
    - Risky Streamer: 40–64
    - Wide-Open Target: 0–39
11. One personal survival rule selected by the player at the end.
12. Copyable result summary for classroom discussion.
13. Restart flow that resets the current run while retaining Best Score and Highest Streak.
14. Sound effects generated with Web Audio API after the first user interaction; sound can be switched off.
15. Responsive layout, keyboard shortcuts 1/2/3 during a mission, reduced-motion support, and dark-mode support.
16. A single `index.html` file with mission data separated clearly from game logic.

### SHOULD HAVE — Version 1, if it does not delay core gameplay

- A subtle scan beam and evidence-highlight animation.
- Streak and Trace Alert feedback with restrained motion.
- A short transition into the final dossier.
- Helpful empty, disabled, success, and error states.
- Local best-score and highest-streak display.

### COULD HAVE — Later

- Additional Agent archetypes.
- More mission packs or alternate story routes.
- Instructor-facing class activity guide.
- Optional export of a result card as an image (not required for Version 1).

### OUT OF SCOPE

- Login, student accounts, student ID collection, leaderboards, multiplayer, online database, analytics, external APIs, server-side services, cloud file storage, in-app purchases, and remote score submission.
- Real OSINT searches or collection of real-world personal information.
- External image/audio assets or third-party JavaScript libraries.
- Any claim that the game can predict a player's real future, personality, employability, or vulnerability.

## 4. User Flow

1. **Start:** read a short briefing and choose an Agent.
2. **Codename:** enter a nickname; show a privacy reminder and a warning if the text resembles sensitive identifying data.
3. **Mission loop (1–10):**
   - Read the simulated situation.
   - Optionally scan clues.
   - Select one of three options, by touch/click or keyboard key 1, 2, or 3.
   - Disable further choices immediately to prevent duplicate submissions.
   - Show ESCAPED! or TRACED!, score changes, explanation, and evidence collected.
   - Continue to the next mission.
4. **Dossier:** after Mission 10, calculate the final score and rank; reveal the fictional five-year scenario based on evidence tags and decision patterns.
5. **Personal rule:** choose one practical rule to follow this week.
6. **Share:** copy a short result summary to the clipboard; show a fallback summary if clipboard access is unavailable.
7. **Restart:** begin a fresh run; preserve Best Score and Highest Streak.

## 5. Mission Content Plan

The following titles are the agreed content direction. Detailed scenarios, clues, options, score effects, evidence tags, and explanations are to be authored in the Mission Data module.

| Mission | Working title | Learning focus | Difficulty |
|---|---|---|---|
| 01 | The Perfect Selfie | Active Footprint; background details | Awareness |
| 02 | Check-in Trap | Location privacy and metadata context | Awareness |
| 03 | The Giveaway Link | Phishing and unnecessary data collection | Awareness |
| 04 | Midnight Pattern | Passive Footprint and behavioral patterns | Investigation |
| 05 | The Hidden Permission | App permissions and data minimization | Investigation |
| 06 | Private Isn't Safe | Context Collapse and resharing | Investigation |
| 07 | Google Login Trap | Identity federation and account exposure | Advanced Threat |
| 08 | The Digital Puzzle | OSINT and data correlation | Advanced Threat |
| 09 | The Double Trap | Trade-offs, hidden conditions, and critical thinking | Advanced Threat |
| 10 | Final Identity Hunt | Correlating multiple footprint types | Final Survival |

### Mission data contract

Keep mission content in a dedicated JavaScript data structure, separate from rendering and game logic. Each mission should define:

- `id`, `title`, `phase`, `scenarioType`
- `scenario` and optional simulated account/post metadata
- `clues` for Scan Clue
- exactly three `options`
- for each option: `label`, `outcome`, `scoreEffects`, `evidenceTags`, `explanation`, and `futureDossierHooks`
- optional `plotTwist` explanation
- a concise learning takeaway

All scenario identities, names, locations, receipts, account handles, and identifiers must be fictional. Do not use real student data.

## 6. Game State and Scoring Rules

### Initial state

| Variable | Initial value | Range / meaning |
|---|---:|---|
| Ghost / Safety Score | 65 | 0–100; higher is safer |
| Exposure Risk | 20 | 0–100%; higher is riskier |
| Reputation | 80 | 0–100; higher is more positive |
| Smart Streak | 0 | Consecutive strong decisions |
| Trace Count | 0 | Count of evidence fragments collected |
| Mission Index | 1 | Missions 1–10 |

The HUD may label Ghost / Safety Score as **Ghost Level** for atmosphere, but the underlying variable must have one canonical name and one value.

### Decision processing

- Each option has explicit, authored score effects in Mission Data.
- Apply effects once only, then clamp Ghost/Safety Score, Exposure Risk, and Reputation to 0–100.
- A strong decision increments Smart Streak. A poor or risky decision resets it to zero and increases Trace Count according to its authored evidence.
- Streak bonuses must be explicit, capped, and included in the score calculation only once. Avoid hidden or repeated bonus application.
- Record evidence tags and their explanations in the Evidence Locker.
- Scan Clue is optional and must not secretly submit an answer or change the player's decision. It reveals a contextual clue that already exists in the scenario.
- A mission choice is irreversible. Disable all answer buttons immediately after the first selection and ignore repeated clicks or key presses during transitions.
- Display the reason for the result; do not rely on color alone.

### Final score

Use a transparent weighted formula for the Version 1 final score:

`Base Survival Score = (GhostSafetyScore × 0.50) + ((100 - ExposureRisk) × 0.30) + (Reputation × 0.20)`

Add a clearly defined Smart Streak bonus, capped at 10 points, then clamp the final result to 0–100 and round to an integer. The exact bonus schedule must be implemented once in the scoring engine and documented in code. Do not count the same streak bonus both during missions and again at the end.

Rank is assigned from the final integer score using the four ranges in Section 3.

### Trackability

Trackability is not a separate required HUD meter in Version 1. If internal logic needs it, derive it consistently from Exposure Risk and Trace Count and document the formula; do not introduce a second competing risk score.

## 7. Five-Year Dossier Rules

- The dossier is a fictional scenario set five years later.
- Select dossier content from authored templates using the player's actual evidence tags and decision pattern.
- Show which collected evidence led to each dossier conclusion.
- Prefer the strongest relevant evidence rather than generating arbitrary or contradictory claims.
- If little evidence was collected, show a low-evidence dossier rather than inventing details.
- Do not claim to know the player's real identity, future, personality, career outcome, or actual online accounts.
- End with a practical, non-judgmental learning message and the player's selected survival rule.

## 8. Data Storage and Privacy

### Security level

**Level 0 — Offline Demo / Prototype**

- No login and no user account.
- No backend, server, database, or external API.
- No network transmission of game data.
- Store only the minimum local statistics needed: Best Score, Highest Streak, and the selected personal survival rule.
- Keep the current run in memory unless a specific recovery need is later approved.
- Provide a clear reset option for locally stored game statistics.
- Codename is temporary and should not be stored in localStorage.
- Do not request real names, student IDs, email addresses, phone numbers, or precise location.
- Never place secrets or credentials in the frontend.

### localStorage keys

Use namespaced, versioned keys, for example:

- `traceMe_v1_bestScore`
- `traceMe_v1_highestStreak`
- `traceMe_v1_survivalRule`

Validate stored values before use and recover safely from missing or malformed values.

## 9. UI / Visual Design

### Design direction

**Modern Tech Command & Sleek Bento — Hybrid Light + Dark**

- Start, Agent selection, and general navigation: light Tech Slate.
- Mission investigation, Scan Clue, Trace Alert, and Evidence Locker: Deep Cyber Slate.
- Final Dossier: dramatic Midnight Tech with restrained cyan highlights.
- Return to a light surface for the personal survival rule and share action.

### Color palette

| Purpose | Color |
|---|---|
| Light canvas | `#eef3f9` |
| Subtle grid | `#dce5f2` |
| Surface | `#ffffff` / `#f8faff` |
| Border | `#cbd5e1` |
| Main text | `#0b1324` |
| Secondary text | `#475569` |
| Action | `#2563eb` → `#0ea5e9` |
| Safe / combo | `#059669` / `#10b981` |
| Alert | `#e11d48` / `#d97706` |
| Midnight surface | `#0f172a` |
| Deep background | `#070d19` |
| Cyan accent | `#38bdf8` |

### Typography

- Thai: Anuphan, with system sans-serif fallback.
- Latin headings: Space Grotesk, with system sans-serif fallback.
- Numeric/status details: JetBrains Mono, with monospace fallback.
- Google Fonts are optional enhancements only; the game must remain usable when offline or when fonts fail to load.

### Layout and accessibility

- Mobile-first, single-column layout, max content width approximately 780px.
- No horizontal scrolling at 390px viewport width.
- Large touch targets and readable text for classroom projection.
- Support `prefers-color-scheme: dark` and `prefers-reduced-motion`.
- Maintain readable contrast and visible keyboard focus.
- Do not use color as the only way to communicate success, failure, or risk.
- Use inline SVG and CSS graphics; no external image or audio assets.

## 10. Technical Architecture

### Runtime

- One self-contained `index.html`.
- HTML5, CSS3, and Vanilla JavaScript only.
- No framework, package manager, build step, external library, server, or API.
- Core game must run offline once the file is available locally.
- Optional Google Fonts may load online; use local fallbacks.

### Code organization inside index.html

Use clearly separated sections:

1. Document metadata and accessible semantic HTML.
2. CSS tokens, layout, responsive rules, themes, and motion preferences.
3. `MISSIONS_DATA` — authored mission content only.
4. `GAME_CONFIG` — constants and score/rank thresholds.
5. `storage` — validated localStorage access.
6. `gameState` — current in-memory run state.
7. `scoringEngine` — bounded metric changes, streak, and final score.
8. `missionEngine` — mission progression, scan, answer lock, and result.
9. `dossierEngine` — evidence-based future templates and rank.
10. `audioEngine` — Web Audio effects, initialized only after user interaction.
11. `uiRenderer` — rendering and accessible status updates.
12. `appController` — event binding, keyboard handling, restart, and clipboard.
13. Initialization and defensive error handling.

Keep data, state, rules, and rendering separate even though they live in one file.

### Performance and resilience

- Avoid unnecessary DOM rebuilds and repeated event listeners.
- Prevent duplicate answer processing.
- Avoid timers or animation loops that continue after a screen changes.
- Handle unavailable localStorage, clipboard, and Web Audio gracefully.
- Do not block gameplay if audio or optional fonts are unavailable.
- Ensure the game remains functional with reduced motion and keyboard-only interaction.

## 11. Module Plan

Develop one module at a time. Each module prompt must preserve the existing project and avoid rewriting unrelated code.

| Module | Scope | Completion evidence |
|---|---|---|
| 1. Foundation & UI | Single-file foundation, visual system, responsive screen shell, navigation between UI states, accessible controls | Start, briefing, mission shell, result shell, and dossier shell render and navigate; no placeholder-only controls |
| 2. Mission Data & Core Flow | Ten authored missions, Scan Clue, answer selection, irreversible decision, progression | All ten missions can be played in sequence with authored content |
| 3. Scoring & Evidence | Metrics, streak, trace tags, Evidence Locker, final score and ranks | Unit-like manual checks confirm score bounds and correct evidence accumulation |
| 4. Interaction & Effects | Web Audio, scan beam, combo, Trace Alert, keyboard controls, motion preferences | Effects work after user gesture and can be disabled; controls do not double-submit |
| 5. Future Dossier & Persistence | Evidence-based five-year reveal, survival rule, copy result, best score/highest streak, restart | Dossier matches actual run; persistent values survive reload; restart resets only the current run |
| 6. Final QA & Optimization | Functional, responsive, accessibility, offline, console, privacy, and regression audit | Test report records each tested item, result, evidence, and unresolved issue |

### Module workflow

Before each module:
1. Save an AI Studio checkpoint or sync the project to GitHub.
2. Apply only the current module prompt.
3. Test the requested behavior.
4. Report results and any errors.
5. Repair before proceeding if a regression is found.

## 12. Module 1 — Foundation & UI

### Objective

Create the initial single-file application foundation and the complete visual shell for the game. This module establishes the design system and screen structure only. It must not pretend that the ten-mission game, scoring, persistence, or final dossier logic is already implemented.

### Required screens

- Start / Briefing screen.
- Agent selection and Codename form.
- Mission screen shell with sample fictional scenario content clearly marked as temporary UI demonstration content.
- Immediate decision-result shell.
- Evidence Locker visual shell.
- Five-Year Dossier visual shell.
- Personal Survival Rule and share-result shell.

### Required interactions in Module 1

- Start screen can move to the briefing/Agent setup state.
- Agent selection works.
- Codename input works and shows a privacy warning for suspicious patterns.
- A clearly labeled UI-demo action can move between the mission, result, Evidence Locker, dossier, and final-rule shells.
- Sound toggle visibly changes its on/off state; actual sound engine is deferred to Module 4.
- Restart returns to the start screen; full game-state reset and stat persistence are deferred to later modules.
- Buttons and navigation must have real behavior. Do not show inert controls as if they work.

### Module 1 exclusions

- No complete mission data.
- No real scoring or streak calculations.
- No actual evidence accumulation.
- No final rank calculation.
- No localStorage persistence.
- No actual Web Audio effects.
- No claim that the game is playable end-to-end yet.

### Module 1 definition of done

- `index.html` exists and contains all code.
- All required UI shells render.
- Navigation/demo interactions work without console errors.
- Hybrid visual language is consistent.
- Layout is usable at 390px and desktop widths.
- No horizontal overflow.
- Reduced-motion and dark-mode preferences are respected.
- No external image/audio assets, libraries, frameworks, or APIs.
- All demo-only behavior is clearly labeled and does not masquerade as completed game logic.

## 13. Final QA Checklist

The final audit is verification only; do not add new features during QA.

- [ ] Start and Agent selection.
- [ ] Codename privacy warning.
- [ ] All 10 missions and progression.
- [ ] Scan Clue in each applicable mission.
- [ ] One-time answer lock and duplicate-input prevention.
- [ ] Score bounds and final score formula.
- [ ] Smart Streak and reset behavior.
- [ ] Exposure Risk and Reputation bounds.
- [ ] Evidence Locker accuracy.
- [ ] Plot Twist / Double Trap explanations.
- [ ] Five-Year Dossier evidence mapping and fictional framing.
- [ ] Rank boundaries (0, 39, 40, 64, 65, 84, 85, 100).
- [ ] Personal survival rule selection.
- [ ] Clipboard success and fallback.
- [ ] Sound toggle and browser audio restrictions.
- [ ] Restart behavior and persistent statistics.
- [ ] Offline behavior.
- [ ] Mobile viewport at 390px.
- [ ] Desktop layout.
- [ ] Dark mode and reduced motion.
- [ ] Keyboard navigation and focus visibility.
- [ ] Browser Console errors and warnings.
- [ ] No personal data transmission or exposed secrets.
- [ ] Regression check of previously verified features.

Report only tests actually performed. Use status labels:
- **Designed** — specified but not implemented.
- **Implemented** — code exists but has not been tested.
- **Tested** — a test was performed; report its result.
- **Verified** — tested successfully against the stated acceptance criteria.

## 14. Decisions Log

| Decision | Agreed direction |
|---|---|
| Project | New application |
| UI | Hybrid Light + Dark Tech |
| Security | Level 0, offline, no login |
| Primary play mode | Individual |
| Wrong answer | Lock Decision; no retry |
| Mission content | Assistant authors all ten missions |
| Difficulty | Progressive / Adaptive |
| Final reveal | Dramatic, evidence-based fictional dossier |
| Codename | Warn on suspicious patterns; do not claim identity verification |
| Technology | HTML5 + CSS3 + Vanilla JavaScript |
| Packaging | One `index.html` file |
| External dependencies | None required; optional Google Fonts only |
| Persistence | localStorage for Best Score, Highest Streak, selected survival rule |
| Data privacy | No real personal data and no network transmission |

### Assumptions to preserve unless the user changes them

1. The initial values are Ghost/Safety Score 65, Exposure Risk 20, and Reputation 80.
2. The HUD uses “Ghost Level” as a display label for the canonical Ghost/Safety Score.
3. Trackability is not a separate HUD metric in Version 1.
4. Mission-specific score effects and evidence mappings will be authored with the mission data in Module 2.
5. The exact Smart Streak bonus schedule will be documented and implemented once in Module 3.
6. Current-run state is kept in memory; only the agreed persistent statistics and survival rule are stored locally.
7. The five-year reveal is a fictional learning device, not a prediction about a real student.
