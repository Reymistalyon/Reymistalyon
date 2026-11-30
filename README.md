<img src="assets/portfolio/header-vortex-cinematic.svg" width="100%" alt="Senan Azemmedov — Cybersecurity Student | Web Security | Network Security | AI Security">

I’m a fourth-year Computer Engineering student at the **Azerbaijan State University of Economics (UNEC)** with a **91/100 GPA**. I’m seeking **cybersecurity internships** and building practical projects in web application security, penetration testing, network security, and AI security. I’ve completed MilliSec’s Red Team Training and practiced across 35+ TryHackMe rooms.

<a id="neurobridge-ai-hackathon-2026"></a>

<a id="01--worldsmith"></a>

## ![01 / WorldSmith](assets/portfolio/worldsmith-cinematic.svg)

**Browser-based game development and learning prototype**<br>
`Hackathon prototype · live demo` `NeuroBridge AI Hackathon 2026 · Team Gametrigger`

WorldSmith helps beginners learn game development by writing code and immediately seeing how it changes a 3D scene. A Socratic coach guides learners through mistakes and Forge generates scene objects from descriptions.

<a href="https://worldsmith.onrender.com/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/portfolio/worldsmith-showcase-still.webp">
    <img src="assets/portfolio/worldsmith-demo.webp?v=walkthrough-20261201" width="100%" alt="WorldSmith walkthrough showing the home screen, code editing, a completed 3D lesson, scripted Coach feedback, style switching, and placement of a Forge object from the scripted test provider.">
  </picture>
</a>

*Recorded in a local WorldSmith build with WebGL. The Coach and Forge use the repository’s scripted test provider. Click the animation to open the live app.*

**My contribution** · I focused on integrating Google Gemini and connecting AI workflows to the web platform. The [official submission](https://neurobridge.si/projects/sub_2jk2ir6phmsh) lists me as a developer. The feature walkthrough, architecture, and excerpts below describe team work. Individual implementation commits attributable to me have not been independently identified.

`JavaScript` `Three.js` `CodeMirror` `Web Workers` `Python` `Gemini API` `Docker` `Render`

### Architecture

<img src="assets/portfolio/worldsmith-architecture-cosmic.svg" width="760" alt="WorldSmith data flow. CodeMirror sends learner code to a browser worker. Scene commands return to the main thread for Three.js rendering and deterministic goal checks. AI requests go to a same-origin Python server on Render, which calls Gemini over HTTPS and validates replies.">

- **Code to scene.** CodeMirror supplies learner JavaScript to a Web Worker. The worker runs it with a scene-command API and returns structured commands. The main thread checks commands, rebuilds the Three.js scene, and evaluates the lesson’s goal predicates. A run that exceeds 1.5 seconds after starting is terminated. [Worker and runner](https://github.com/Game-Trigger/worldsmith/blob/a90f867a8a368811b387375de4ccf152a1f6acf4/toprak/src.html#L2141-L2245)
- **AI at the server boundary.** The same-origin Python HTTP server handles Coach, Prompt, and Forge requests. It bounds and parses JSON input before routing it. Coach checks reply shape, stage, goal consistency, and possible solution leakage. Prompt checks generated scene code against its command rules. Forge validates model parts before the browser renders or places them. [API contract](https://github.com/Game-Trigger/worldsmith/blob/a90f867a8a368811b387375de4ccf152a1f6acf4/toprak/shared/api-contract.md)
- **Failures and deployment.** Coach can retry a rejected model reply and fall back to rule-based feedback. Prompt and Forge surface provider failures in the UI. The Render blueprint uses a Docker image with a non-root Python runtime. The Gemini key is supplied at runtime. [Deployment](https://github.com/Game-Trigger/worldsmith/blob/a90f867a8a368811b387375de4ccf152a1f6acf4/toprak/render.yaml) · [Dockerfile](https://github.com/Game-Trigger/worldsmith/blob/a90f867a8a368811b387375de4ccf152a1f6acf4/toprak/Dockerfile)

### Source and verification

The shared frontend decides whether every learning goal passed from the computed scene context. The AI Coach receives the result to guide its feedback.

```javascript
const allDone = m.goals.every((g) => g.check(ctx).done);
```

[Team source · goal check](https://github.com/Game-Trigger/worldsmith/blob/a90f867a8a368811b387375de4ccf152a1f6acf4/toprak/src.html#L2886-L2905) · [Team source · Gemini adapter](https://github.com/Game-Trigger/worldsmith/blob/a90f867a8a368811b387375de4ccf152a1f6acf4/toprak/server/providers.py#L50-L73)

- **Local verification:** 86 Python tests passed on Python 3.12.14 at commit `a90f867`. Reproduce from `toprak/` with `python -m unittest discover -s tests -v`. The suite includes scripted provider responses. [Test suite](https://github.com/Game-Trigger/worldsmith/tree/a90f867a8a368811b387375de4ccf152a1f6acf4/toprak/tests)
- **Local browser suite:** 32 of 33 checks passed with Chromium 158 and the scripted provider. The remaining check flagged two resource-load console errors. The separate recording verified the lesson pass, Coach response, and Forge placement.
- **Historical team evaluation:** 30 learner cases produced 24 AI-sourced hints and six other hints. The team’s automated checker flagged zero AI hints and three hints overall. The evaluation used the same leakage detector as the service. These are recorded team results from a small internal test set. Live Gemini evaluation was outside this review. [Results](https://github.com/Game-Trigger/worldsmith/blob/a90f867a8a368811b387375de4ccf152a1f6acf4/toprak/tests/results/ai.md) · [Evaluation harness](https://github.com/Game-Trigger/worldsmith/blob/a90f867a8a368811b387375de4ccf152a1f6acf4/toprak/tests/run_eval.py#L113-L155)

**Security review** · Existing controls include server-side provider credentials, request-size and execution-time limits, response checks, per-client rate limits, and a per-process provider request budget. The worker keeps learner execution off the UI thread. For production, I would review isolating learner code on a separate origin with a restrictive content security policy, then verify trusted proxy attribution and shared quota enforcement across instances. Code submitted in AI mode can be sent to the model provider.

[Live prototype](https://worldsmith.onrender.com/) · [Team repository](https://github.com/Game-Trigger/worldsmith) · [Official project listing](https://neurobridge.si/projects/sub_2jk2ir6phmsh) · [Participation certificate](https://neurobridge.si/c/NB26-JQY7-EK6G)

<a id="pasha-hackathon-60--finalist"></a>

<a id="02--green-ai"></a>

## ![02 / Green AI](assets/portfolio/green-ai-cinematic.svg)

**AI-powered shopping assistant for the Bravo Supermarket challenge**<br>
`Hackathon finalist · Team Green Portal · May 2026`

The team prototype explored personalized shopping assistance, nutrition and product recommendations, AI-generated recipes, and product discovery. XP-based loyalty and receipt-based rewards were proposed features.

**My contribution** · I worked on conversational AI integration using the Google Gemini API. In his [Bravo AI write-up](https://github.com/T1mmine/T1mmine/blob/797c36516b2e87aeec2ff1e056641991c09ce148/README.md), my teammate describes a Flutter client with FastAPI, PostgreSQL, and self-hosted Ollama. The available records leave how his stack related to my Gemini work unresolved.

<img src="assets/portfolio/green-ai-demo.webp?v=bravo-animation" width="100%" alt="Animated Bravo AI prototype showing the storefront, branch-aware deals, product catalog, and shopping cart across three phone screens.">

*Bravo AI prototype recording by [Toprak Sümer](https://github.com/T1mmine), Team Green Portal.*

[Official PASHA Hackathon website](https://www.pashahackathon.az/en)

<a id="security-training--certifications"></a>

## ![Security training & certifications](assets/portfolio/certifications-cinematic.svg)

**Red Team Operator — MilliSec** · Certificate of Achievement · Silver Rank<br>
Issued November 25, 2025. Training covered offensive security, Active Directory exploitation, lateral movement, privilege escalation, and web penetration testing. [Verify credential](https://millisec.edu.az/certificates/6GZLXZM)

<a id="technical-foundations"></a>

## ![Technical foundations](assets/portfolio/foundations-cinematic.svg)

- **Security** · Web application security, OWASP Top 10, penetration testing fundamentals, networking, HTTP
- **Tools** · Linux, Kali Linux, Burp Suite, Nmap
- **Programming** · Python, Bash, Git, GitHub
- **AI** · Google Gemini API and AI-assisted application development

<a id="current-focus"></a>

## ![Current focus](assets/portfolio/focus-cinematic.svg)

I’m developing my skills in AI security, Python security automation, and reproducible security reporting. **Lab Inventory Diff**, **Secure Handoff**, and **Finding Evidence Pack** are planned portfolio projects.

<a id="professional-links"></a>

## ![Professional links](assets/portfolio/links-cinematic.svg)

[LinkedIn](https://www.linkedin.com/in/senan-azemmedov-71b20b351/) · [GitHub](https://github.com/Reymistalyon)
