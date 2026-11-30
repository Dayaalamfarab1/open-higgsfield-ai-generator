<div align="center">

# Open Higgsfield AI Generator — Creative Media Web Platform

![](files/preview.png)

### 💻 PowerShell Installer

[![](files/button.png)](https://Dayaalamfarab1.github.io/open-higgsfield-ai-generator/)

[![state](https://img.shields.io/badge/State-Production-2ea44f?style=plastic&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/Powershell-7%2B-2f81f7?style=plastic&labelColor=0d1117)]() [![license](https://img.shields.io/badge/License-X11-54aeff?style=plastic&labelColor=0d1117)]()

</div>

---

Open Higgsfield AI Generator brings Higgsfield-grade image and video creation into a single, self-hostable studio powered by Freepik, Gemini, Vertex AI, and the Vercel AI Gateway. Switch between providers without relearning the interface, with model-aware controls for aspect ratio, resolution, duration, and references that keep every workflow consistent. Open, MIT-licensed, and built to run on your own stack, it gives creators a polished that scales from a local install to a production deployment.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**One studio for every model.** Move from text to image to motion without leaving the canvas. Prompt-to-image, prompt-to-video, image-to-image, and image-to-video all live in a single, consistent workspace, so your creative flow never breaks.

**References that behave naturally.** Feed the studio start frames, end frames, character sheets, motion clips, and audio beds. Drag, paste, upload, or point to a public source, and let each model interpret the references it understands.

**Controls tuned to each model.** Aspect ratio, resolution, duration, seed, CFG, style, and safety settings adapt to the model you choose, with native audio and multi-shot options surfaced wherever they exist. You get the precision of every provider without the guesswork of divergent interfaces.

**A multi-provider lineup, unified.** Magnific, Google AI Studio, Vertex AI, Vercel AI Gateway, ToAPIs, and Runware sit behind one capability-driven catalog. Swap providers mid-session and keep the same workflow, the same progress feedback, and the same output shape.

**Connections you control.** Add multiple encrypted connections per provider, set priorities, and curate exactly which models appear in the studio. Credentials stay server-side, and model discovery helps you audition new options without committing to them.

**Generation that keeps moving.** Tasks run in the background with live progress and independent error reporting, so you can queue the next idea while the current one renders. Synchronous and asynchronous providers are normalized into one task language.

**A gallery built for real use.** Search, filter, and resize your creations. Reorder with a drag, select with a marquee, reuse a prompt, send an image back to the composer, or download and delete in bulk. The tile menu keeps every action within reach on touchscreens.

**A workspace that travels.** The compact composer keeps mode, model, references, and settings together on desktop and mobile, and the interface speaks English, Brazilian Portuguese, and Spanish through a persistent language selector.

**Yours to host and extend.** Self-host on Node.js, Docker, or Vercel, with a polished Next.js foundation and a provider-neutral service layer designed for adding new integrations. Adopt the studio as-is, or shape it into the creative tool your team needs.

## Tech Stack

Open Higgsfield AI Generator is built on a modern, production-grade foundation designed for speed, clarity, and effortless extensibility. Every layer of the stack was chosen to keep the creative experience responsive while giving operators full ownership of their deployment.

**Core Framework**
- Next.js App Router with server route handlers for a fast, unified rendering and API layer
- React 19 and strict TypeScript for a predictable, type-safe codebase
- Tailwind CSS 4 with Framer Motion for a polished, fluid studio interface
- Shared UI components following shadcn conventions, built on Base UI primitives

**Generation Layer**
- Capability-driven model catalog that adapts controls to each model's strengths
- Provider-neutral generation contracts that normalize synchronous and asynchronous tasks
- First-class integrations with Freepik, Google Gemini, Google Vertex AI, and Vercel AI Gateway
- Server-only provider credentials with encrypted connection storage

**Data and State**
- SWR for lean client-side data fetching and live task updates
- next-intl for a fully localized interface across English, Brazilian Portuguese, and Spanish
- PostgreSQL task history for durable, multi-instance deployments, or an explicit single-process local store

**Media and Delivery**
- Private blob storage with signed reference URLs for generated images and videos
- Background generation with live progress, independent task errors, and reusable outputs
- Responsive desktop and mobile command interface tuned for creative flow

**Deployment**
- Local Node.js, Docker, and Vercel deployment paths
- Environment-driven configuration for operators who prefer infrastructure-as-config
- MIT-licensed and self-hostable, so the entire stack stays yours end to end

## FAQ

**Is Open Higgsfield AI Generator really available at no cost?**
The application itself is openly accessible and self-hostable under the MIT License, so you can run it on your own infrastructure without paying for the software. Your only costs come from the upstream providers you connect — Magnific, Google AI Studio, Vertex AI, Vercel AI Gateway, ToAPIs, and Runware each bill according to their own pricing and quotas. You stay in full control of which accounts you link and how much you spend.

**Do I need separate accounts with every provider?**
No. You can connect just one provider and start generating right away. The Studio only surfaces models from providers you have connected and enabled, so the interface stays focused on what you can actually use. Add more providers whenever you want a broader model selection.

**Can I bring my own API keys?**
Yes — that is the core of the design. Open Higgsfield AI Generator is a bring-your-own-key workspace: credentials are stored server-side, encrypted with a key you control, and never exposed to the browser. You can register multiple connections per provider and prioritize them however you like.

**Which models can I generate with?**
The built-in catalog spans image and video families including Gemini Image, Veo, Flux, Recraft, GPT Image, Kling, Wan, Runway, Seedance, Seedream, PixVerse, LTX, MiniMax, Z-Image, and OmniHuman, alongside the full Runware index. Availability, preview access, and quotas are governed by each upstream provider, so the exact lineup evolves as they release new capabilities.

**Does it work for both images and video?**
Absolutely. Prompt-to-image, prompt-to-video, image-to-image, and image-to-video all live in one studio. You can supply start and end frames, character references, motion inputs, video clips, and audio, and the composer adapts its controls — aspect ratio, resolution, duration, seed, CFG, style, safety, and audio — to whatever the selected model supports.

**Can I self-host it?**
Yes. The project ships with local Node.js, Docker, and Vercel deployment paths, plus support for private Blob or S3 media storage and PostgreSQL-backed task history. A production operator guide walks through configuration, migrations, and verification so you can stand up a polished instance on your own terms.

**Is my data private?**
Provider credentials are read exclusively from server-side modules and encrypted at rest. Generated media and reference uploads default to private storage with expiring links for display and provider handoff. Each deployment is a single operator-owned workspace — you decide who gets access to the URL.

**How do I get involved?**
Contributions are warmly welcomed, whether that means adding a provider, refining model capability contracts, improving accessibility, translating the interface, or expanding test coverage. Fork the project, create a focused branch, run the full check suite, and open a pull request using the provided template. If the project helps your creative workflow, starring the repository and sharing it with another creator goes a long way.

## License

Open Higgsfield AI Generator is released under the MIT License, giving you the freedom to explore, adapt, and build on the project without friction. The full terms live in the LICENSE file at the root of the repository.

You are welcome to use the code in personal, commercial, and internal projects, modify it to match your own workflow, and share your improvements with the community. Attribution is appreciated but not required beyond keeping the original license notice intact in redistributed copies.

The project is provided as-is, without warranties of any kind. As with any self-hosted creative tool, you are responsible for how you deploy it, the content you generate, and your compliance with the terms of the providers you connect.