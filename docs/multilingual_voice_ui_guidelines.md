# Multilingual Voice-First UX & Implementation Guidelines

Last updated: 2025-11-24  
Owner: Voice Experience Working Group

These guidelines define interaction models, technical configurations, and operational practices for any multilingual, voice-first surface in the Pronunciation Coach ecosystem. They emphasize intuitive onboarding, culturally aware responses, strong recognition accuracy, and inclusive accessibility.

---

## 1. Goals & Success Criteria
- Deliver consistent UX patterns that scale to any supported language or voice skill.
- Maintain ≥95% correct-intent capture in quiet environments and ≥85% with background noise ≤65 dB.
- Keep user recovery paths <2 turns after any recognition or NLP failure.
- Ensure WCAG 2.2 AA compliance for hybrid voice + visual surfaces.

---

## 2. Supported Languages & Engine Recommendations

| Language | Primary ASR Engine | Backup Engine | Notes |
| --- | --- | --- | --- |
| English (US/UK) | Google Speech-to-Text v2 (Enhanced) | Azure Speech | Rich acoustic models; enable `en-US` + `en-GB` dynamic boosting. |
| Spanish (LATAM/ES) | Azure Speech | Deepgram Nova-2 | Use locale-specific acoustic model (`es-MX`, `es-ES`). Apply phoneme-level pronunciation lexicons for regional names. |
| French (FR/CA) | Google Speech-to-Text | Vosk (offline) | Enable diarization off, word-level confidence on. Provide fallback offline corpus for field demos. |
| Mandarin Chinese | iFlytek Open Platform | Azure Speech | Needs tone-aware language model; treat Pinyin hints as pronunciation boosts. |
| Portuguese (BR/PT) | Deepgram Nova-2 | Google Speech-to-Text | Boost diacritics handling; enable noise suppression level 2. |
| Hindi | Azure Speech | Whisper Large-V3 (on-device) | Configure transliteration output for hybrid UI surfaces. |

**Engine selection rules**
- Always pair a cloud engine with either an on-device or alternate vendor fallback.
- Maintain per-language config bundles (sampling rate, VAD settings, profanity filters, phrase hints).
- Log recognition confidence and engine choice for analytics comparison.

---

## 3. Core UX Principles
- **Voice-first framing:** Voice actions should be the fastest happy path; visual affordances act as reinforcement, not prerequisite.
- **Predictable states:** Each interaction exposes `Idle → Listening → Processing → Response`. Communicate transitions via earcons, haptics (mobile), and concise captions.
- **Cultural sensitivity:** Localize idioms, politeness strategies, and honorifics; never literal-translate success/failure copy without linguistic QA.
- **User control:** Provide low-friction ways to pause, cancel, or switch languages mid-flow.
- **Progressive disclosure:** Offer short prompts first; provide more guidance only after two consecutive misunderstandings.

---

## 4. Interaction Blueprint

1. **Invocation & Onboarding**
   - Provide a single-tap or wake-word entry.
   - First-run explains supported languages and how to switch; store preference.
2. **Listening State**
   - Visual indicator (pulsing ring) + subtle earcon.
   - Auto-timeout after 6 s of silence; prompt user before discarding input.
3. **Processing State**
   - Show language + engine iconography for transparency.
   - For >800 ms latency, display micro-copy (“Checking pronunciation…”).
4. **Response & Confirmation**
   - Mirror user intent in same language.
   - Offer confirm/undo options through both voice command (“undo”) and soft buttons.

---

## 5. Language Detection & Switching

### Detection Heuristics
1. **User preference** (profile setting) has highest priority.
2. **Device locale + recent session** acts as initial seed.
3. **Automatic spoken-language ID** (SLID) runs on first 2 seconds of audio; confidence ≥0.8 overrides device locale.
4. **Explicit switch command** (“Switch to Spanish”) immediately reconfigures ASR + TTS and updates preference.

### Flow Overview

```mermaid
flowchart TD
    A[Voice invocation] --> B{Has stored preference?}
    B -->|Yes| C[Load preference bundle]
    B -->|No| D[Seed from device locale]
    D --> E[Run SLID on first utterance]
    C --> F{User requested switch?}
    E --> F
    F -->|Yes| G[Confirm switch verbally + visually]
    F -->|No| H[Run ASR with active bundle]
    G --> H
    H --> I{Confidence < threshold?}
    I -->|Yes| J[Offer retry / fallback language]
    I -->|No| K[Continue workflow]
```

### Implementation Notes
- Keep SLID lightweight (<120 ms) by using on-device models (e.g., Vosk lang-id) before cloud ASR.
- Cache last 3 languages per user for quick switching UI chips.
- When uncertainty persists, ask the user in both top languages: “I heard Spanish. Continue in Spanish or stay in English?”

---

## 6. Pronunciation & Accent Handling
- Maintain phoneme dictionaries per language; allow educators to append IPA-based overrides.
- Use pronunciation scoring APIs (e.g., Azure Speech Pronunciation Assessment) for feedback, but never gate actions solely on score.
- Normalize diverse accents by enabling **word boosting** for region-specific vocabulary plus user-provided names.
- Introduce **accent profiles** (self-selected or inferred) that adjust pronunciation thresholds and sample sentences.
- For thick accents, switch to phoneme-alignment scoring; respond with actionable tips (“Focus on the ‘th’ sound in ‘thought’”).

---

## 7. Error, Confirmation & Retry Patterns

| Scenario | Detection Signal | UX Response | Technical Action |
| --- | --- | --- | --- |
| Soft no-match | Confidence 0.4–0.7 | “I didn’t catch that. Try saying it slower.” + retry button | Reuse cached audio, lower VAD aggressiveness. |
| Hard fail | Confidence <0.4 or ASR timeout | “Still having trouble. Would you like to type or pick from suggestions?” | Offer text input or sample intents; log issue. |
| Ambient noise | VAD detects >65 dB for >1 s | Visual banner “Background noise detected” + prompt to move | Pause ASR, enable beamforming/noise suppression. |
| Multi-lingual ambiguity | SLID <0.6 for top languages | Ask user which language; display list of recent languages | Hold response until confirmation. |
| Success confirmation | Intent resolved | Echo user intent + next step (“Starting Spanish quiz…”) | Provide undo window (3 s). |

Retry rules:
- Limit to 2 automatic retries; third failure routes to fallback modality (text or guided choices).
- Always carry over the last utterance transcript into fallback UI for transparency.

---

## 8. Speech Recognition Configuration
- **Sampling rate:** 16 kHz minimum; promote 24 kHz for tonal languages.
- **Automatic punctuation:** Enabled for languages with consistent punctuation (EN, ES, FR); disabled for Mandarin, Hindi.
- **Profanity filter:** Respect regional norms; default to “mask” rather than “block.”
- **Endpointing:**  
  - Silence timeout: 800 ms for short commands, 1500 ms for pronunciation drills.  
  - Max utterance length: 10 s; warn users at 8 s.
- **Custom phrase hints:**  
  - Add lesson vocabulary, user names, local slang.  
  - Weight boosts between 5–20 depending on rarity.
- **Noise suppression:** Combine hardware AEC with software spectral subtraction; expose “noisy environment” toggle that increases suppression but warns about possible clipping.

---

## 9. Accessibility & Inclusivity
- Provide simultaneous captions of both prompts and user utterances when screen real estate allows.
- Offer speech rate adjustments (0.75×–1.25×) and alternate voice timbres for TTS outputs.
- Support tactile feedback (vibration) when entering/exiting listening on mobile.
- Detect long pauses or stutters; gently offer “Need more time? Say ‘pause’.”
- Ensure fallbacks for deaf/hard-of-hearing users: allow manual text input, ASL video references, or IPA displays.
- Design earcons within 500–2000 Hz for better audibility; keep duration <500 ms.

---

## 10. Cultural & Linguistic Considerations
- Work with native reviewers to validate tone, politeness levels, and local idioms.
- Respect local privacy expectations (e.g., inform EU users about temporary audio storage).
- Provide locale-aware examples (sports, measurements, holidays) to increase relatability.
- Avoid gendered assumptions; allow the user to specify pronouns for personalized responses.

---

## 11. Analytics, Logging & Privacy
- Log anonymized metrics: language, engine, confidence, error type, retry count, latency buckets.
- Store audio snippets only with explicit consent and auto-delete after 30 days.
- Surface quality dashboards broken down by language, accent, and device category.
- Enable opt-out toggles within settings; disclose how voice data is used for training.

---

## 12. Testing & Validation Plan
- **Manual multilingual tests:** Collect 10 native + 10 non-native speakers per language; record in quiet and noisy environments.
- **Synthetic testing:** Use TTS libraries (e.g., Coqui, ElevenLabs) to generate accented samples and stress-test recognition configs.
- **Accent stress tests:** Evaluate with heavy accents (e.g., Spanish speaker in English); measure pronunciation scoring variance.
- **Noise scenarios:** Play background samples (cafeteria, traffic) at 45/60/75 dB while running scripted utterances; ensure fallback triggers correctly.
- **Edge cases:** Test mid-utterance language switches, partial phrases, whispering, and speech impairments.
- **Regression automation:** Create nightly batch that replays canonical utterances through each engine/config; alert if WER increases >2%.
- **UX validation:** Run usability sessions with screen reader users and novices to confirm discoverability of retry/undo actions.

---

## 13. Implementation Checklist
- [ ] Define per-language config bundle in `lib/core/config/voice_language_profiles.dart`.
- [ ] Implement detection flow per diagram with SLID + user overrides.
- [ ] Add shared error & retry components (`VoiceErrorCard`, `AmbientNoiseBanner`).
- [ ] Instrument analytics events (`voice.recognition.start`, `.success`, `.fallback`).
- [ ] Connect QA harness to automated regression tests outlined above.

Adhering to these standards will keep future voice experiences intuitive, accurate, and accessible across all languages supported by Pronunciation Coach.

