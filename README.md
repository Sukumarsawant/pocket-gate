> **Idea-stage entry for iQOO Builders Cup.** The app is built from 16 Dec.

# Pocket Gate

**A voice agent for your Android phone that drafts the action and waits for your tap before it spends, sends or changes anything.**

Track: Productivity (also fits FinTech and Commerce)

## The problem

Phone agents are getting good at reading the screen and tapping for you. The risk is that one misheard word or one wrong tap can pay the wrong person, send a message to the wrong group or switch off a security setting. Today people either do everything by hand or trust an agent fully. There is nothing in between that is fast enough to use every day.

## The idea

Pocket Gate puts a permission gate between the agent and the phone.

1. You speak a request, for example "pay the electricity bill" or "tell Mom I'll be late".
2. The app reads the current screen through Android's accessibility service and drafts the exact action it would take.
3. Every drafted action gets a risk tier. Read-only actions run straight away. Anything that spends money, sends a message or changes a setting stops at the gate.
4. At the gate you see one card: what will happen, to whom and for how much. One tap approves it.
5. After approval there is a short undo window before the action is final, where the action allows it.
6. Every action, approved or denied, goes into an audit log on the phone.

## Risk tiers

- **Tier 0, read-only:** reading the screen, searching, opening an app. Runs without asking.
- **Tier 1, reversible:** creating a draft, setting a reminder. Runs, with undo.
- **Tier 2, outward or settings:** sending a message, changing a setting. Needs one tap.
- **Tier 3, money:** any payment or purchase. Needs one tap with the amount and payee shown, and is blocked outright above a limit the user sets.

## Why it belongs on the phone

The agent sees your banking, chat and settings screens, so that data should not leave the phone. Pocket Gate runs speech recognition and the language model on the device by default: Gemini Nano where the phone supports it, and a small quantised model (1 to 3 billion parameters) through llama.cpp otherwise. The gate itself is plain code, not a model call, so it is instant and works offline.

## Feasibility

- **Stack:** Kotlin with Jetpack Compose, AccessibilityService for screen reading, Android SpeechRecognizer for voice, Room for the audit log, WorkManager for the undo timer.
- **Prototype plan (16 to 20 Dec):** five working flows (approve, deny, undo, a read-only action and a blocked payment), recorded on a real phone.
- **Measured, not claimed:** the prototype will ship with a script that records latency, battery use, memory and temperature on the device, so every number in the submission comes from a real run.

## Real-world impact

- Makes phone agents safe enough for people who handle money on their phone, including first-time smartphone users and elderly parents.
- Gives families and small businesses an audit trail of what an assistant did and who approved it.
- Keeps personal screens private because nothing is sent to a server by default.

## Business viability

- A free app for individuals, with a paid family plan for shared limits and a shared audit log.
- An SDK so other assistant apps and banks can add the same gate to their own agents.
- Phone makers can ship it as a system safety layer for their built-in assistants.

## Risks and how we handle them

- **Model is wrong about the screen:** the gate shows the drafted action in plain words before anything outward happens, so a wrong draft is caught at the tap.
- **Accessibility misuse:** the app only acts when the user speaks a request, never in the background, and logs every action.
- **Slow phones:** the gate and the read-only path do not need the model; the model can fall back to a smaller size.
