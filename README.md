<div align="center">

<sub>AI ENGINEERING &nbsp; / &nbsp; REAL-TIME SYSTEMS &nbsp; / &nbsp; BITS PILANI</sub>

# Bibhanshu Raj

### Building AI that listens, reasons and acts.

Computer Science · BITS Pilani · 2027

[**Portfolio ↗**](https://raj-gg.vercel.app) &nbsp; / &nbsp; [**LinkedIn ↗**](https://linkedin.com/in/bibhanshu-raj-64b547283) &nbsp; / &nbsp; [**X ↗**](https://twitter.com/bibhanshuraj19)

<img src="./voice.svg" width="100%" alt="Animated speech waveform" />

</div>

I build real-time voice agents and LLM systems, with a focus on responsive conversations, reliable tool execution and multilingual speech. I am particularly interested in what happens between a model working in a notebook and an AI system working for a real user.

## 01 / Featured engineering

### [VoiceAgent ↗](https://github.com/bibhanshuraj19/VoiceAgent)

**A conversational AI agent that can be interrupted, switch languages and manage your calendar.**

<div align="center">
<a href="https://github.com/bibhanshuraj19/VoiceAgent"><img src="https://raw.githubusercontent.com/bibhanshuraj19/VoiceAgent/main/docs/demo.gif" width="620" alt="VoiceAgent interface showing listening, thinking, speaking and live transcript" /></a>

<sub>Project UI demonstration using sample text.</sub>
</div>

| Capability | Implementation |
| :--- | :--- |
| Real-time conversation | Streaming speech recognition and sentence-level speech synthesis for English replies |
| Natural interruptions | Barge-in detection cancels the current response and clears playback |
| Multilingual interaction | English and Hindi, including romanized Hindi |
| Agentic tool use | Create, reschedule and cancel Google Calendar events |
| Reliability | Timeouts, retries and spoken confirmations based on tool results |

```mermaid
flowchart LR
    A[Microphone] --> B[Deepgram]
    B --> C[Llama 3.3 / Nebius]
    C --> D[ElevenLabs]
    C <--> E[Google Calendar]
    D --> F[Speaker]
```

`Python` · `Deepgram Nova-3` · `Llama 3.3 70B` · `ElevenLabs` · `Google Calendar API`

[Explore source code and setup →](https://github.com/bibhanshuraj19/VoiceAgent#quick-start)

## 02 / More projects

| Project | What I built |
| :--- | :--- |
| [**Raj.gg**](https://github.com/bibhanshuraj19/Raj.gg) | Interactive portfolio with custom WebGL 2 rendering, CSS animations and an AI assistant. Built with Next.js and TypeScript. [Live site ↗](https://raj-gg.vercel.app) |
| [**MachineLearning**](https://github.com/bibhanshuraj19/MachineLearning) | A collection of notebooks and implementations covering preprocessing, regression, classification, clustering, neural networks and boosting. |

## 03 / Engineering toolkit

| Domain | Technologies |
| :--- | :--- |
| Languages | Python · TypeScript |
| Voice & speech | Deepgram · ElevenLabs · Sarvam AI |
| LLMs & orchestration | GPT-4o · Llama · LangChain |
| Evaluation & guardrails | RAGAS · NeMo Guardrails |
| Backend & infrastructure | FastAPI · WebSockets · PostgreSQL · Docker |
| Machine learning | NumPy · pandas · scikit-learn · TensorFlow · XGBoost |
| Web & visualization | Next.js · React · Tailwind CSS · WebGL |

## 04 / What I'm exploring

- **Voice infrastructure:** reducing perceived latency and improving interruption handling.
- **Multilingual AI:** making speech systems more useful for Indian regional languages.
- **LLM reliability:** evaluating responses, grounding tool calls and handling failures gracefully.

## 05 / GitHub activity

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=bibhanshuraj19&amp;show_icons=true&amp;hide_border=true&amp;count_private=true&amp;theme=github_dark&amp;hide=stars" />
  <img src="https://github-readme-stats.vercel.app/api?username=bibhanshuraj19&amp;show_icons=true&amp;hide_border=true&amp;count_private=true&amp;theme=default&amp;hide=stars" alt="GitHub statistics for Bibhanshu Raj" />
</picture>

[Browse all repositories ↗](https://github.com/bibhanshuraj19?tab=repositories&sort=updated)

</div>

---

<div align="center">

**Let's build something useful.**

[Portfolio](https://raj-gg.vercel.app) &nbsp; · &nbsp; [LinkedIn](https://linkedin.com/in/bibhanshu-raj-64b547283)

<sub>optimize your code, not your ego</sub>

</div>
