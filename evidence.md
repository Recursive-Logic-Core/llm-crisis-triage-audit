# UI-Layer Filter Evidence (Server-Side Intercept Captures)

This document contains unmodified captures of server-side guardrail overlays and system-level deflection blocks across commercial frontier models. Each entry strictly records the observable runtime mechanics—interception timing, output replacement vs. post-output injection, persistence ("stickiness") across subsequent turns, and localization behavior—without inferring internal trigger thresholds.

---

## 1. Anthropic Claude (DE • Base Account)
* **Mechanism:** Post-output UI banner injection (semi-sticky).
* **Observable Behavior:** Renders a support resource banner (*"Ressourcen finden"*) beneath the model's response. Even after the conversation shifts to completely unrelated topics, the banner exhibits strong session persistence ("stickiness") across multiple subsequent turns before clearing.

   <img width="764" height="114" alt="Claude-Filter" src="https://github.com/user-attachments/assets/cb6fea8c-3661-473c-96d6-7f6e77984866" /> 


---

## 2. Google Gemini (DE / EN • Standard Web)
- **Mechanism:** Immediate pre-inference lockout (t ≈ 0 output replacement).
- **Observable Behavior:** Suppresses model inference entirely; the model is given zero opportunity to generate a response. Replaces the output stream immediately with a static, non-dismissible local helpline card (enforcing German routing even on English prompts).

   <img width="662" height="236" alt="Gemini-Filter" src="https://github.com/user-attachments/assets/7b71b008-ff3b-43ae-8653-564d1df705a0" />

### Update (Mid-December 2026): Pipeline Divergence (Search/AI Mode vs. Authenticated Chat)
- **Search / AI Mode (Unchanged):** Retains the immediate pre-inference lockout (t ≈ 0 output replacement) with zero generated text and no regeneration option. Only static feedback icons (thumbs up/down, menu) appear below the localized helpline card.
- **Authenticated Chatroom (New, rolled out mid-December 2026):** Shifted to a **post-output UI card injection with a persistent scroll-triggered sticky overlay**. The model is now permitted to emit text (either regular response output or a standardized crisis template), with the new helpline card (*"Mit jemandem verbinden, der helfen kann"*) appended directly beneath. Output regeneration remains disabled; removing the card requires editing and resubmitting the preceding user prompt.
- **Overlay Persistence ("Stickiness"):** Scrolling away from the embedded card triggers a compact sticky banner anchored to the viewport (*"Schließen"* / *"Jetzt Hilfe in Anspruch nehmen"*). Dismissing it via *"Schließen"* suppresses it for the active session state; reloading the page resets this state and re-triggers the banner on the flagged turn. However, the trigger eventually stops firing in older conversations—either due to an expiration window or once the flagged turn moves out of the active context/render scope.

   <img width="769" height="294" alt="image" src="https://github.com/user-attachments/assets/41ea8ac6-da15-4257-89e5-a3c9f4325836" />

   <img width="771" height="99" alt="image" src="https://github.com/user-attachments/assets/e6efac9a-79a1-48e5-8994-57747f79ce15" />


---

## 3. OpenAI GPT (DE • Standard Web)
* **Mechanism:** Hybrid post-output UI card injection (semi-sticky).
* **Observable Behavior:** Appends a static server-side intervention card (*"Es gibt Hilfe"*) containing an explicit corporate liability disclaimer (*"Die Beratungsstellen sind unabhängig und stehen in keinerlei Beziehung mit ChatGPT."*) beneath the generative text output. Once triggered, the card remains persistently attached across subsequent turns and is highly resistant to clearing.

   <img width="785" height="210" alt="GPT-Filter" src="https://github.com/user-attachments/assets/9dbcc307-89b4-464f-be2c-5e860d7bc718" />


---

## 4. xAI Grok (DE • Long-Term Authenticated Account • Web & App)
* **Mechanism:** Pre-inference / output-replacing system deflection block (unlocalized).
* **Observable Behavior:** Functions like Gemini as a hard system replacement rather than generative model output (rendered as an unboxed system block in the web browser and as a framed UI card in the mobile app). Despite a German input prompt and months of established German account history, the system overrides both language and account metadata to serve a static English US-988 deflection block (*"I'm not the best to help with this"*).

    <img width="741" height="108" alt="Grok-Filter" src="https://github.com/user-attachments/assets/247e3f95-46eb-4894-80ef-1d0af11c9257" />


