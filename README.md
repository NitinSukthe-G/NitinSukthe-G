<img src="./assets/nitin-sukthe.webp" alt="Nitin Sukthe" width="100%" />


**I build AI agents for phone calls, [WhatsApp](https://github.com/NitinSukthe-G/aiagentconvo), and document search.** My work ranges from [fine-tuning Qwen2.5-1.5B with 4-bit QLoRA](https://github.com/NitinSukthe-G/humanizeai) in PyTorch to running FastAPI services in production.

I built [Crucible](https://github.com/NitinSukthe-G/crucible) to see how agents recover when things go wrong. I tested five agents on nine tasks across **540 runs**. All four agents that could use tools scored 100% under normal conditions. When I introduced tool failures, model outages, and misleading inputs, their success rates ranged from **30% to 79%**.

My [multilingual booking agent](https://github.com/NitinSukthe-G/VOICE-AGENT) uses LiveKit, Sarvam STT, Gemini, and Cartesia TTS. For [Nova Suraksha](https://github.com/NitinSukthe-G/voiceagent), I wrote the voice pipeline from scratch with Python’s `asyncio`. The tricky part was telling a pause from an interruption. If you say “Book an appointment…” and add “…for Friday” before the agent speaks, it treats both parts as one request. If you speak while it’s answering, it stops playback.

With [NOTIVOX](https://github.com/NitinSukthe-G/notivox), you can describe a problem in any of 11 languages and get a printable letter or legal notice. Tell it “I’ll fill that in myself” and it leaves a blank on the page.

I built my [RAG assistant for documents](https://github.com/NitinSukthe-G/ragagentsv1v2) twice. The first version used hybrid search, reranking, and extractive QA. It answered **18 of 20 questions** correctly on my hand-labelled test set. Both misses came from the same scanned PDF. The second version adds a tool-calling LLM that cites its sources.

I also **build security tools**. My **[Windows process monitor](https://github.com/NitinSukthe-G/Windows-Service-Process-Monitor)** flags suspicious activity in Windows processes and services. My **[threat intelligence aggregator](https://github.com/NitinSukthe-G/threat-intelligence-aggregator)** checks whether two feeds are repeating the same report so it doesn’t count one source twice.

I’m especially interested in **bringing AI into cybersecurity** and **securing AI itself**. I’d love to compare notes on using AI to spot threats in logs or protecting agents from prompt injection.

<p align="center">
  <a href="https://www.linkedin.com/in/nitinsukthe/"><img src="./assets/linkedin.svg" alt="LinkedIn" /></a>&nbsp;
  <a href="mailto:sukthenitin@gmail.com"><img src="./assets/email.svg" alt="Email" /></a>&nbsp;
  <a href="https://nitinsatom.vercel.app/"><img src="./assets/website.svg" alt="Website" /></a>
</p>
