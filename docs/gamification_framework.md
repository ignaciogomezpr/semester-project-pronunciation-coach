# Lightweight Gamification Framework

Last updated: 2025-11-24  
Owner: Learning Experience Working Group

This framework defines motivational mechanics that support the Pronunciation Coach learning model without turning the experience into a game. Every mechanic ties directly to evidence-based learning outcomes (habit formation, self-efficacy, spaced repetition).

---

## 1. Guiding Principles
- **Learning-first:** Mechanics must reinforce lesson objectives (pronunciation accuracy, vocabulary retention) rather than distract.
- **Psychological safety:** Avoid punitive messaging; focus on positive reinforcement and actionable nudges.
- **Transparency:** Clearly explain why a reward appears and how to earn the next one; no hidden rules.
- **Lightweight visual style:** Use subtle animations, minimalist badges, and typography rather than skeuomorphic game assets.

---

## 2. Core Mechanics Overview

| # | Mechanic | Trigger Condition | Reward / Feedback | UI Component(s) | Rationale |
| --- | --- | --- | --- | --- | --- |
| 1 | Daily Streaks | Complete ≥1 practice session per calendar day | Streak counter increment, gentle reminder when streak jeopardized | `StreakPill` near avatar + daily reminder toast | Builds habit loops; aligns with daily pronunciation practice recommendations. |
| 2 | Micro-goals | Complete 3 targeted challenges (e.g., “Master the ‘th’ sound”) | Animated checkmark + micro-insight (“You mastered 3 tricky sounds”) | Inline checklist inside lesson card | Encourages chunking; supports self-efficacy via small wins. |
| 3 | Progress Bar | Finish lesson modules (introduction → drill → reflection) | Real-time fill animation + milestone markers at 25/50/75/100% | Sticky horizontal bar atop lesson view | Provides competence feedback and reduces abandonment mid-lesson. |
| 4 | Pronunciation Score Milestones | Achieve pronunciation score ≥ threshold (e.g., 80%) in 5 words | Confetti microburst + unlock advanced sentence | Modal chip overlay + optional share link | Gives mastery evidence; ties to research on performance rewards improving retention if tied to skill. |
| 5 | Weekly Focus Quest | Complete assigned theme (e.g., “Pitch & tone week”) with ≥4 sessions | Unlocks contextual tip pack + optional avatar accent accessory | `QuestCard` on dashboard + badge library slot | Keeps variety, drives sustained practice across content types. |
| 6 | Reflection Loop | Submit voice reflection or self-rating after lesson | Personalized encouragement + next lesson suggestion | Bottom sheet with rating scale and text prompt | Encourages metacognition; strengthens long-term retention. |
| 7 | Supportive Nudges | Detect 48h inactivity or drop in accuracy >10% | Send push/email with empathetic message + quick-start link | Notification templates + home banner | Prevents churn while keeping tone supportive. |
| 8 | Social Accountability (Optional) | Opt-in buddy or coach review finished drill | Shareable recap + coach feedback slot | Share sheet + coach comments widget | Mirrors accountability research; optional to avoid pressure. |

---

## 3. Detailed Logic & Data Requirements

### 3.1 Daily Streaks
- **Data:** Completion timestamp, timezone normalization, grace period counter (user earns 1 “freeze” per 7-day streak).
- **Trigger:** CRON job at local midnight recalculates streak; push warning at T-6 hours if streak at risk.
- **Feedback:** `StreakPill` shows number + fire icon; degrade gently (“Let’s spark it again”) after streak loss.

### 3.2 Micro-goals
- **Definition:** Each lesson defines 3 micro-goals (sound accuracy, speed, comprehension). Goals auto-reset per lesson.
- **Trigger:** On goal completion event, show inline celebratory check; after all 3, surface reflection prompt.
- **Data:** `micro_goal_progress` table keyed by user + lesson + goal_type.

### 3.3 Progress Bar
- **Computation:** Weighted progress (Intro 15%, Drill 60%, Reflection 25%).
- **Triggers:** On module completion, animate fill from current to new percentage, respecting reduced-motion settings.
- **UI:** Always visible in lesson screen; collapses to compact dot indicator on small screens.

### 3.4 Pronunciation Score Milestones
- **Input:** Rolling window of last 5 scored words.
- **Trigger:** Average score ≥80%; additional milestone at ≥90% unlocks “Pro Tips.”
- **Reward:** Display milestone chip; offer shareable snippet summarizing improvement since last milestone.

### 3.5 Weekly Focus Quest
- **Setup:** Every Monday, assign theme (system-generated) aligned with curriculum gap analysis.
- **Completion:** Finish 4 sessions tagged with theme; failure auto-expire Sunday night without penalty.
- **Reward:** Unlocks themed tips + visual accent accessory (color overlay on avatar). Emphasize educational value in messaging.

### 3.6 Reflection Loop
- **Trigger:** After lesson completion, prompt for self-rating (1–5) + optional audio note.
- **Reward:** Provide adaptive suggestion (“Next try the rhythm drill”) and display trendline over week.
- **Data use:** Feed into personalization model; show daily reflection streak separately from practice streak.

### 3.7 Supportive Nudges
- **Signals:**  
  - Inactivity >48 h.  
  - Accuracy drop >10% week-over-week.  
  - Quest not started by Thursday.
- **Message tone:** Empathetic, actionable tips (“Two quick sentences to get back on track”). Avoid guilt.
- **Channels:** In-app banner first; escalate to push/email only if marketing consent = true.

### 3.8 Social Accountability
- **Opt-in:** Settings > “Invite coach/friend.” Requires consent for sharing summaries.
- **Trigger:** On lesson completion, send recap to buddy with highlight + “Send encouragement” CTA.
- **Reward:** User sees supportive comment + micro boost animation.

---

## 4. KPI Framework

| KPI | Definition | Target | Related Mechanics |
| --- | --- | --- | --- |
| 7-day retention | % of new users active day 7 | +5pp vs baseline | Streaks, nudges |
| Lesson completion rate | Lessons finished / lessons started | >80% | Progress bar, micro-goals |
| Weekly active learners (WAL) | Unique learners completing ≥2 sessions/week | +10% | Weekly quest, reflections |
| Pronunciation improvement | Avg. score uplift over 4 weeks | +8% | Milestones, micro-goals |
| Reflection participation | % lessons with reflection entry | 60% | Reflection loop |

Instrumentation notes:
- Track `gamification.event` events with `mechanic_id`, `trigger_reason`, `reward_type`, `session_id`.
- Build Looker dashboards trendline per mechanic + KPI.

---

## 5. Testing & Validation Plan
- **A/B test low-fidelity prototypes:** Use clickable Figma mocks to compare baseline vs. gamified flows; measure task completion time and qualitative feedback.
- **Simulated user paths:** Scripted interactions running through mocked backend to ensure trigger logic fires under expected data scenarios (streak loss, accuracy drop, etc.).
- **Flow validation:** Conduct think-aloud sessions with 3–5 pilot users; ensure mechanics feel supportive, not infantilizing.
- **Lesson integrity check:** Run educators through gamified flow to confirm cues do not interrupt pedagogy.
- **Telemetry rehearsal:** Use staging data to verify events and KPI calculations before enabling in prod.

---

## 6. Implementation Checklist
- [ ] Add `gamification_profiles.dart` defining mechanic configs (thresholds, copy, assets).
- [ ] Build reusable UI components (`StreakPill`, `QuestCard`, `ReflectionSheet`, `MilestoneChip`).
- [ ] Create server rules for streak calc, weekly quests, and accuracy-based nudges.
- [ ] Instrument analytics + push notification templates.
- [ ] Launch phased rollout (5% → 25% → 100%) with A/B measurement.

Adhering to this framework ensures motivational elements remain purposeful, evidence-backed, and aligned with pronunciation mastery outcomes.

