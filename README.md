## Udit Daftary

I build AI agents where the model proposes and code decides: policy envelopes, eval harnesses, human-in-the-loop. B.Tech IT at VIT (2028), Founder and Lead Engineer of [Vaarta](https://vaartahq.com).

### What I build

- **[PayUpPal](https://github.com/uditdaftary/RPay-build-recovery-agent)**: receivables-recovery agent, built solo in 10 days. A Gemini strategist picks 1 of 8 strategies inside an 11-rule fail-closed policy envelope. On a 70-invoice synthetic ledger it withheld 18 of the 19 legal notices the calendar baseline sent.
- **[vaarta-llm-grounding](https://github.com/uditdaftary/vaarta-llm-grounding)**: the grounding check from Vaarta, which tracks 35+ competitors per customer daily. Drops any LLM claim that cannot be traced to a source and fails closed.
- **[KGCR](https://github.com/uditdaftary/KGCR_Cloud_Project_2026)**: graph-grounded compliance advisor with a bounded 3-pass review and human escalation. Graph traversal recovered the path in 12 of 12 injected multi-hop defects that Checkov missed. I lead the 3-person team.
- **Aeryal Flow** (company work, no public repo): a LoRA fine-tuned Qwen3-4B agent over MCP designs drone shows behind a deterministic fail-closed safety kernel. 3 live shows of up to 25 drones, zero safety violations.

Also: [interactive-voice-agent](https://github.com/uditdaftary/interactive-voice-agent), a local-first voice agent that narrates PDF and EPUB and takes spoken interruptions.

### How I work

I write expectations down before a run and report failures with the results. In PayUpPal's live run, post-checks corrected 7 of 20 outputs, all at 0.95 confidence, the same as most correct ones. Irreversible actions wait for a human, and its one escalation did.

Python, TypeScript, C++. LLM agents, evals, MCP, LoRA, RAG. Gemini, Qwen3, Ollama. FastAPI, AWS, Terraform.

[LinkedIn](https://www.linkedin.com/in/uditdaftary) | [vaartahq.com](https://vaartahq.com)
