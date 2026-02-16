# AI Video Generator

## The Problem

**Scenario:** You're a content creator, marketer, or educator who needs to produce multiple videos every week to maintain audience engagement on social media. But creating videos is time-consuming—you need to brainstorm ideas, write scripts, film content, and edit. If you outsource it, production costs become expensive. You need a way to automatically generate video ideas AND create the actual videos without hiring a video production team.

**What Gets Solved:** This workflow completely automates video creation. Every day, it generates a new complete video (idea, script, cinematic direction, AND the final MP4 file) and saves it to your cloud storage ready to post.

---

## How It Works End-To-End

**Start:** Workflow triggers on a schedule (daily, hourly, or manually).

**Step 1 → Idea Generation**  
Google Gemini AI creates a complete video concept including:
- A catchy social media caption with hashtags
- A detailed story/concept for the video (12 sentences)
- Visual environment description (lighting, mood, setting, props)

**Step 2 → Transform to Production Prompt**  
The AI takes that raw idea and converts it to a professional cinematic prompt describing:
- Exact camera movements and angles
- Lighting and color requirements
- Actor positioning and emotions
- Audio/atmosphere details
- Visual style (modern, vintage, documentary, etc.)

**Step 3 → Generate Video**  
Google Veo3 (AI video generation) creates an actual cinematic video from the prompt. Takes 1-2 minutes.

**Step 4 → Check Completion**  
System polls Veo3 to confirm video is done. If not ready, waits 1 minute and checks again.

**Step 5 → Save & Share**  
- Downloads the video file
- Saves to Google Drive
- Creates a public shareable link

**Step 6 → Track Everything**  
Creates a record in Google Sheets with: video caption, concept, environment, status, and Drive link.

**End:** You have a complete, ready-to-post video in your spreadsheet. Download and upload to TikTok, Instagram, or YouTube.

---

## What You Need

- Google Account (Drive + Sheets)
- Google Gemini API Key (for idea + prompt creation)
- Google Veo3 API Key (for video generation)
