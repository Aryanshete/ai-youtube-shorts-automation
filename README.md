# AI YouTube Shorts Automation

Autonomous AI workflow that discovers trending topics, generates AI-powered short-form videos, and publishes directly to YouTube using LLM-driven workflow automation.

## Overview

This project is a fully automated AI content generation pipeline built using n8n.

The system continuously discovers trending topics, generates engaging YouTube Shorts scripts using LLMs, synthesizes voice narration, assembles media assets, renders vertical videos, and uploads them automatically.

This project demonstrates practical AI workflow orchestration, API integration, autonomous content generation, and production automation.

---

## Real-World Impact

- Published **77+ fully automated YouTube Shorts**
- Generated **3,200+ organic views**
- Fully autonomous scheduled publishing workflow
- Multi-API production deployment

---

## Performance Proof

Real YouTube analytics from deployed automation:

![YouTube Analytics](assets/youtube-analytics.jpeg)

---

## Architecture

```text
Google News RSS
      ↓
Trending Topic Scoring
      ↓
Duplicate Topic Detection
      ↓
Topic Cleaning
      ↓
LLM Script Generation (Groq)
      ↓
Script Parsing & Voice Optimization
      ↓
Hashtag Generation
      ↓
Voice Synthesis (VoiceRSS)
      ↓
Temporary Audio Hosting
      ↓
Scene Segmentation
      ↓
Visual Prompt Generation
      ↓
Stock Media Retrieval (Pexels)
      ↓
Timeline Assembly
      ↓
Video Rendering (Shotstack)
      ↓
Render Polling
      ↓
Video Download
      ↓
Automated YouTube Upload
```

Detailed architecture:
See [`docs/architecture.md`](docs/architecture.md)

---

## Tech Stack

### AI / LLM
- Groq API
- Llama 3.1 8B
- Prompt Engineering

### Workflow Automation
- n8n

### Media Processing
- Shotstack
- VoiceRSS

### Content Sources
- Google News RSS
- Pexels API

### Distribution
- YouTube Data API

---

## Core Features

### Automated Trend Discovery
Fetches trending topics from multiple Google News RSS feeds.

### Intelligent Topic Ranking
Scores headlines using custom trend scoring logic to identify viral candidates.

### Duplicate Prevention
Uses persistent workflow memory to prevent reposting duplicate topics.

### AI Script Generation
Generates short-form viral scripts using LLM-based prompt engineering.

### Automated Hashtag Generation
Creates optimized Shorts hashtags dynamically.

### Voice Synthesis
Converts generated scripts into automated narration.

### Scene-Based Visual Generation
Breaks scripts into scenes and generates matching visual search prompts.

### Automated Media Retrieval
Fetches stock vertical video clips automatically.

### Video Rendering Pipeline
Builds full 1080×1920 vertical YouTube Shorts.

### Autonomous Publishing
Uploads generated content directly to YouTube.

---

## Repository Structure

```text
ai-youtube-shorts-automation/
│
├── workflow/
│   └── ai-youtube-automation.json
│
├── docs/
│   └── architecture.md
│
├── assets/
│   └── youtube-analytics.jpeg
│
├── .env.example
├── .gitignore
└── README.md
```

---

## Setup Instructions

### 1. Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/ai-youtube-shorts-automation.git
cd ai-youtube-shorts-automation
```

---

### 2. Configure Environment Variables

Copy:

```bash
cp .env.example .env
```

Fill in your API credentials:

```env
GROQ_API_KEY=
SHOTSTACK_API_KEY=
PEXELS_API_KEY=
VOICERSS_API_KEY=
```

---

### 3. Import Workflow into n8n

Import:

```text
workflow/ai-youtube-automation.json
```

---

### 4. Configure YouTube OAuth Credential

Inside n8n:

- Open Credentials
- Add Credential
- Select **YouTube OAuth2 API**
- Connect your YouTube account

---

### 5. Activate Workflow

Enable scheduling and run the workflow.

---

## Security

Sensitive credentials are excluded from this repository.

API secrets are loaded using environment variables.

YouTube OAuth credentials must be configured locally inside n8n.

---

## Future Improvements

- Replace temporary hosting with S3-compatible storage
- AI thumbnail generation
- Title A/B testing
- Multi-language content generation
- Analytics feedback optimization loop
- Content performance scoring

---

## Why This Project Matters

This project demonstrates:

- AI workflow engineering
- LLM application development
- API orchestration
- autonomous agent-like automation
- production deployment
- scalable workflow design
- real-world measurable impact

---

## License

MIT