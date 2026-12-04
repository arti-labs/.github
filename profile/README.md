<div align="center">

  <img src="./assets/logo.svg" width="96" alt="Arti Labs" />

  <h1>Arti Labs</h1>

  <h3>Where Intelligence Meets Creativity.</h3>

  <p>
    Local-first AI · Creative Intelligence · Media Production
  </p>

</div>

---

## About Us

Arti Labs is building an integrated ecosystem of local-first
artificial intelligence and creative production technologies.

Our mission is to empower creativity through intelligent,
independent, and continuously evolving AI systems.

We believe that artificial intelligence should enhance human
creativity while preserving privacy, ownership, and control.

## Our Ecosystem

<table>
  <tr>
    <td width="56" align="center">
      <img src="./assets/brain.svg" width="32" alt="Arti AI" />
    </td>
    <td>
      <strong>
        <a href="https://github.com/arti-labs/arti-ai">Arti AI</a>
      </strong>
      <br/>
      <strong>Creative Intelligence</strong>
      <br/>
      Local-first AI for music composition, screenwriting,
      novel writing, and creative intelligence.
    </td>
  </tr>
  <tr>
    <td width="56" align="center">
      <img src="./assets/cpu.svg" width="32" alt="Arti Comfy" />
    </td>
    <td>
      <strong>
        <a href="https://github.com/arti-labs/arti-comfy">Arti Comfy</a>
      </strong>
      <br/>
      <strong>Media Generation Engine</strong>
      <br/>
      Self-hosted GPU infrastructure powered by ComfyUI
      for image, audio, and video generation.
    </td>
  </tr>
  <tr>
    <td width="56" align="center">
      <img src="./assets/clapperboard.svg" width="32" alt="Arti Studio" />
    </td>
    <td>
      <strong>
        <a href="https://github.com/arti-labs/arti-studio">Arti Studio</a>
      </strong>
      <br/>
      <strong>Creative Production Platform</strong>
      <br/>
      End-to-end creative production, project management,
      and automated media generation workflows.
    </td>
  </tr>
</table>

## Architecture

```mermaid
flowchart TD
    USER["Creative Workspace"]
    STUDIO["Arti Studio<br/>Production Orchestration"]
    AI["Arti AI<br/>Creative Intelligence"]
    COMFY["Arti Comfy<br/>Media Generation"]

    USER --> STUDIO
    STUDIO <-->|API| AI
    STUDIO <-->|API| COMFY

    classDef ai fill:#8B5CF6,stroke:#7C3AED,color:#FFFFFF
    classDef comfy fill:#0891B2,stroke:#0E7490,color:#FFFFFF
    classDef studio fill:#16A34A,stroke:#15803D,color:#FFFFFF

    class AI ai
    class COMFY comfy
    class STUDIO studio
```

Each platform is independently deployable and communicates
through documented integration APIs.

### Arti AI

The creative intelligence layer.

- Local language models
- Music composition
- Screenwriting
- Novel writing
- Creative agents and skills
- Knowledge and long-term memory
- Creative evaluation
- Controlled learning and improvement

### Arti Comfy

The media generation layer.

- ComfyUI infrastructure
- GPU resource management
- Image generation
- Video generation
- Audio rendering
- Model management
- Workflow execution
- Media artifact generation

### Arti Studio

The production orchestration layer.

- Creative project management
- Idea discovery
- Creative planning
- Storyboard management
- Asset management
- Automated production workflows
- Quality review and revision
- Finalization and publishing

## Our Philosophy

| Principle | Description |
| --- | --- |
| Local-first | Keep AI inference and creative data under user control. |
| Privacy by design | Protect creative work and sensitive information. |
| Creative intelligence | Prioritize originality, quality, and artistic expression. |
| Modular architecture | Build independent and extensible systems. |
| Continuous improvement | Learn from validated feedback and evaluation. |
| Human-centered | Keep creators in control of their work. |
| Quality over speed | Prioritize meaningful and high-quality results. |

## Technology

<p>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/NVIDIA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="NVIDIA" />
  <img src="https://img.shields.io/badge/ComfyUI-0891B2?style=flat-square" alt="ComfyUI" />
  <img src="https://img.shields.io/badge/Local_AI-8B5CF6?style=flat-square" alt="Local AI" />
</p>

## Development Status

The Arti Labs ecosystem is under active development.

Features and technologies described above represent
the intended architecture and development direction.

---

<div align="center">

  <img src="./assets/logo.svg" width="40" alt="Arti Labs" />

  <p>
    <strong>Built for creativity. Powered by intelligence.</strong>
  </p>

  <sub>Arti Labs · Where Intelligence Meets Creativity.</sub>

</div>
