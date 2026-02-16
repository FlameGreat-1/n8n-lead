# WhatsApp AI Assistant

## The Problem

**Scenario:** You need customer support available 24/7, but hiring 24/7 customer service staff is expensive. Your customers ask the same questions repeatedly via WhatsApp—about your products, services, policies. You need an intelligent assistant that can handle text messages, voice notes, images, and videos, understand what customers are asking, and provide helpful answers automatically without human intervention.

**What Gets Solved:** This workflow turns your WhatsApp Business number into an intelligent AI assistant. Customers can send anything—text, voice, images, videos—and the assistant understands it all and responds instantly. Available 24/7, handles all message types, learns conversation context.

---

## How It Works End-To-End

**Start:** Customer sends a message to WhatsApp Business number (text, voice, image, or video).

**Step 1 → Message Received**  
Workflow detects incoming message.

**Step 2 → Classify Message Type**  
System identifies what type it is:
- **Text**: Process directly
- **Audio**: Transcribe to text first
- **Image**: Analyze and describe
- **Video**: Watch and summarize

**Step 3 → Process Content**

**For Text:**
- If too long, create summary of key points
- Understand the question

**For Audio:**
- Transcribe voice to text using Gemini
- Process as text question

**For Images:**
- AI analyzes what's in the image
- Extracts any text visible in image
- Describes objects, people, scenes

**For Videos:**
- AI watches the video
- Describes what's happening
- Extracts key information

**Step 4 → Generate Response**  
AI creates an answer using:
- Wikipedia for factual questions
- Context from conversation history
- Custom knowledge you configure
- General knowledge

**Step 5 → Send Back**  
Response sent to customer via WhatsApp instantly.

**Step 6 → Remember Context**  
System remembers conversation history so follow-up questions get good answers.

**End:** Customer gets instant answer. They can ask follow-up questions. System handles everything 24/7.

---

## What You Need

- WhatsApp Business Account
- Google Gemini API Key (for audio/image/video understanding)
- OpenAI API Key (optional, for text enhancement)
