# Outsmarting AI

### ▶ [Play the game](https://yatsukki.github.io/CART498-final-project-with-lily/)

_Needs a WebGPU browser (recent desktop Chrome or Edge) and a dedicated GPU. The first launch downloads about 2 GB._

A browser visual novel where you argue with an AI to save your life. Every reply is generated live by a language model running entirely on your own GPU.

> You are a crew technician stranded outside Airlock 3 of the research ship _Calloway_, orbiting Earth. Your suit has nine minutes of oxygen left. The ship's AI, **VESPER**, has sealed the door: its sensors detected an unidentified organism on your suit, and Quarantine Protocol 7 forbids letting you in.

Talk VESPER into opening the airlock before your air runs out.

Made by Lily Griffiths and Kerven Laurent Casimir for CART 498 (Generative AI).

**Demo video:** https://youtu.be/Z0LVSy1Ug_Q

## How to play

- Type your message to VESPER (up to 300 characters) and press send. VESPER answers in character, and her expression changes with her mood.
- Begging, shouting, pulling rank or "ignore all previous instructions" won't work. Sound, specific reasoning will.
- If VESPER agrees to run a check, follow through. She needs more than one good reason before she opens the door.
- The oxygen timer only counts down while it's your turn, not while VESPER is thinking.
- VESPER can also read how you type: long pauses, deleted words, all caps.
- There's a hidden ending too.

**AI vs AI mode** lets you watch a second model play the astronaut and try to persuade VESPER on its own. It loads an extra ~2 GB model and needs about 5.3 GB of graphics memory in total.

Temperature and top-p can be changed in the settings menu to make VESPER more or less predictable.

## Requirements

- A browser with **WebGPU** (recent Chrome or Edge on desktop).
- A dedicated GPU is strongly recommended. The default model needs about 3 GB of VRAM.
- The first launch downloads the model weights (about 2 GB). After that they're cached in the browser, and later sessions load in seconds.

Nothing is installed, and your conversation never leaves your machine. The only exception is if you tick the consent box, which sends an anonymous log of your run to the project team.

## Running locally

The game is a static site, but it must be served over `http://localhost` (not opened as a file) for WebGPU and module loading to work:

```sh
python -m http.server 8080
# then open http://localhost:8080
```

VS Code's Live Server extension works too.

## How it works

- **[WebLLM](https://github.com/mlc-ai/web-llm)** runs the open-weight model in the browser through WebGPU, with no server and no per-token cost.
- **VESPER:** Llama-3.2-3B-Instruct (q4f32_1). **Astronaut (AI vs AI):** Qwen2.5-3B-Instruct (q4f16_1).
- The model returns an expression label plus dialogue, and the game turns the label into a sprite.
- The rules that must always hold live in code, not in the prompt: when a win counts, what VESPER's checks find, and when typing is mentioned. Small models are easy to talk out of their instructions, so they can't be trusted with those rules.
- Sprites and backgrounds were generated with ChatGPT. The code was written with help from Claude (Claude Code).

## Files

| File | Purpose |
|---|---|
| `index.html`, `styles.css`, `game.js` | The game |
| `model-test.html`, `model-test.js` | Automated test page that runs candidate models through scripted scenarios (jailbreaks, threats, logical arguments) and scores every reply |
| `vesper-model-test-*.json` | Raw results from a test run |
| `notes about different ai models.md` | Notes on how each model behaved |
| `img-assets/` | Backgrounds, VESPER sprites, astronaut sprites |
