# Google Gemini Omni Avatar Guide

A comprehensive guide to creating realistic AI avatar videos using **Google Gemini Omni**. This repository covers avatar creation, prompt engineering, JSON prompting, Google Flow integration, Veo video generation, subscription details, credits, and best practices.

> **Who is this repository for?**
>
> - AI creators
> - Content creators
> - Developers
> - Prompt engineers
> - Marketing teams
> - Anyone interested in AI-generated videos

---

# Table of Contents

- Overview
- Features
- Prerequisites
- Creating Your Personal Avatar
- Creating Videos
- Prompt Engineering
- JSON Prompting
- Using the Same Avatar in Google Flow
- Creating Videos with Veo
- Google AI Pro Subscription
- Google Flow Credits
- Free Google AI Pro with Jio
- Repository Structure
- Best Practices
- References

---

# Overview

Google Gemini now allows you to create a **Personal Avatar** that can speak naturally in AI-generated videos.

Once your avatar is created, it can be reused across Google's AI ecosystem, including:

- Gemini Omni
- Google Flow
- Veo Video Generation
- Other supported Google AI creative tools

This means you only need to create your avatar once.

---

# Features

This repository includes:

- Step-by-step setup guide
- Avatar creation walkthrough
- Prompt engineering examples
- JSON prompt examples
- Google Flow integration
- Veo video generation workflow
- Best practices
- Sample prompts
- Screenshots
- Example videos

---

# Prerequisites

Before getting started, you need:

- Google Account
- Google AI Pro subscription (or eligible free access)
- Access to Gemini Omni
- Smartphone (required for avatar creation)

---

# Step 1 — Open Gemini

1. Open Gemini in your browser.
2. Sign in with your Google account.
3. Verify that your account has access to Gemini Omni.

---

# Step 2 — Create Your Personal Avatar (One-Time Setup)

1. Click **Add Files**
2. Select **More Uploads**
3. Choose **Avatar**
4. Scan the QR code
5. Record your face and voice
6. Wait for processing
7. Click **Use Avatar**

> This setup is only required once.

---

# Step 3 — Create Your First Video

1. Start a new Gemini chat.
2. Select your personal avatar.
3. Write your prompt.
4. Generate the video.
5. Review the output.

---

# Prompt Engineering Example

A good prompt should describe:

- Script
- Emotion
- Camera
- Background
- Lighting
- Style
- Aspect Ratio

Example

> Create a realistic talking-head video using my personal avatar.
>
> Background: Modern office
>
> Lighting: Warm natural light
>
> Camera: Eye-level medium close-up
>
> Expression: Friendly and confident
>
> Script:
>
> "Hi everyone! Today I'll show you how to create AI videos using Google Gemini Omni."
>
> Aspect Ratio: 16:9

---

# JSON Prompting Example

Gemini also performs well with structured prompts.

Example:

```json
{
  "scene": {
    "location": "Modern Office",
    "background": "Minimal workspace",
    "lighting": "Warm cinematic lighting",
    "camera": {
      "shot": "Medium Close-up",
      "angle": "Eye Level",
      "movement": "Static"
    }
  },
  "avatar": {
    "usePersonalAvatar": true,
    "expression": "Friendly",
    "gesture": "Natural hand movements"
  },
  "audio": {
    "voice": "Original",
    "tone": "Professional"
  },
  "script": "Hi everyone! Today I'll show you how to create AI videos using Google Gemini Omni Avatar.",
  "output": {
    "resolution": "1080p",
    "aspectRatio": "16:9",
    "duration": "10 seconds"
  }
}
```

Structured prompts are easier to maintain and work especially well for multi-scene videos.

---

# Continue the Same Scene

One of the best features of Gemini is scene continuity.

Instead of creating every scene from scratch, you can continue the previous video.

Example:

> Continue the previous scene.
>
> Keep the same avatar, background, lighting, outfit, camera angle, facial expressions and voice.
>
> The avatar smiles and says:
>
> "Now let's move to the next feature."

This keeps every generated clip visually consistent.

---

# Use Your Avatar in Google Flow

Your Personal Avatar is not limited to Gemini.

The same avatar can also be used inside **Google Flow**, Google's AI filmmaking tool.

Flow allows you to:

- Create multi-scene movies
- Build longer stories
- Maintain scene consistency
- Generate cinematic videos
- Chain multiple prompts together
- Edit scenes interactively

This makes Flow ideal for:

- Product demos
- AI podcasts
- Tutorials
- Short films
- Marketing videos

---

# Create Videos Using Veo

Google Veo is Google's video generation model.

You can use Veo to generate:

- Cinematic videos
- B-roll
- Product shots
- Establishing shots
- Animated sequences
- AI commercials

Many creators combine:

Personal Avatar (Gemini)
↓

Google Flow
↓

Veo generated scenes

to produce professional-quality AI videos.

---

# Google AI Pro Subscription

Many advanced AI features require **Google AI Pro**.

Benefits include:

- Higher Gemini usage limits
- Personal Avatar
- Google Flow
- Veo access
- Deep Research
- NotebookLM enhancements
- 5 TB Google Storage
- Gemini in Gmail, Docs and Workspace

Feature availability and usage limits depend on your subscription tier. :contentReference[oaicite:0]{index=0}

---

# Google Flow Credits

Google Flow uses a credit system.

Credits are consumed when generating:

- Videos
- Scenes
- Cinematic shots
- Veo generations

Your monthly credit allocation depends on your Google AI subscription plan. Check your Google AI dashboard for your current balance and limits. :contentReference[oaicite:1]{index=1}

---

# Get Google AI Pro Free with Jio (India)

If you're in India, eligible Jio users can currently claim **18 months of Google AI Pro at no additional cost**.

At the time of writing, eligible users generally need:

- A Jio SIM
- An eligible prepaid or postpaid plan
- Activation through the MyJio app
- A Google account

The offer includes access to Google AI Pro features such as Gemini, Flow, Veo, and expanded cloud storage. Eligibility requirements and available plans may change, so always verify the latest details before activating. :contentReference[oaicite:2]{index=2}

---

# Best Practices

- Keep each scene between 8–10 seconds.
- Use conversational scripts.
- Maintain the same lighting and camera angle across scenes.
- Reuse the same avatar for consistency.
- Use JSON prompts for complex workflows.
- Generate short clips and combine them in a video editor.
- Iterate with follow-up prompts to improve results.

---

# Screenshots

This repository includes screenshots demonstrating:

- Avatar creation
- Gemini interface
- Prompt examples
- Generated videos
- Google Flow workflow
- Veo generation

---

# References

- Google Gemini Documentation
- Google AI Pro Documentation
- Google Flow Documentation
- Google Veo Documentation
- Jio Google AI Pro Offer Documentation

---

## Contributing

Contributions, improvements, prompt examples, and workflow optimizations are welcome. Feel free to open an issue or submit a pull request.

## License

This repository is intended for educational purposes. Please ensure your use of Google AI services complies with Google's terms of service.
