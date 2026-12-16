# AI Engine

Planned capability: AI-assisted alert explanation and investigation guidance, potentially using a local model through Ollama.

Guardrails:
- Treat alert content as untrusted input.
- Minimize and sanitize context before model submission.
- Do not send secrets or unnecessary personal data.
- Clearly label generated text as AI output.
- Do not allow the model to execute commands or perform remediation.
- Provide evidence references from the input alert where feasible.
- Evaluate hallucination, consistency, and usefulness against a curated test set.
- Keep the analyst responsible for decisions.
