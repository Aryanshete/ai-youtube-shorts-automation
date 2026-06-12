# Architecture Overview

## Workflow Pipeline

```text
Google News RSS Feeds
↓
Trending Topic Scoring
↓
Topic Deduplication (Workflow Static Memory)
↓
Topic Cleaning
↓
LLM Script Generation (Groq)
↓
Script Parsing + Voice Optimization
↓
Hashtag Generation
↓
AI Voice Synthesis (VoiceRSS)
↓
Audio Upload (Temporary File Hosting)
↓
Scene Segmentation
↓
Visual Prompt Generation (Groq)
↓
Stock Video Retrieval (Pexels)
↓
Video Extraction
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

---

## Technologies Used

- n8n
- Groq LLM API
- Pexels API
- Shotstack API
- VoiceRSS API
- YouTube Data API
- Google News RSS
