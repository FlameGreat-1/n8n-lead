# AI Meeting Assistant

## The Problem

**Scenario:** You have back-to-back meetings with different people, and you don't have time to prepare. You know you've emailed some of these people before, maybe you've seen them on LinkedIn, but you don't remember the context. You walk into each meeting unprepared—forgetting what you discussed last time, missing recent professional updates, not knowing their current role or accomplishments. You need a briefing for each attendee automatically sent to you right before the meeting starts.

**What Gets Solved:** This workflow automatically researches every attendee 1 hour before your meeting, finds your last email conversation with them, checks their LinkedIn profile for recent updates, and sends a complete meeting brief to your WhatsApp so you walk in prepared.

---

## How It Works End-To-End

**Start:** Workflow checks your Google Calendar every hour.

**Step 1 → Find Upcoming Meetings**  
Looks for any meetings scheduled within the next hour.

**Step 2 → Extract Attendees**  
Reads the meeting invitation and pulls out attendee names and email addresses using AI.

**Step 3 → Research in Parallel**  
For each attendee, simultaneously:
- **Email Search**: Finds your last email conversation. Summarizes what you discussed, what was agreed, any follow-ups.
- **LinkedIn Search**: Scrapes their LinkedIn profile. Extracts professional background, recent posts, accomplishments, current role.

**Step 4 → Combine into Brief**  
AI creates one comprehensive meeting brief that includes:
- Meeting date, time, and calendar link
- Each attendee's role and experience
- Your last conversation with them
- Recent professional news about them

**Step 5 → Send to WhatsApp**  
Sends the complete brief to your WhatsApp 1 hour before the meeting starts.

**End:** You receive a WhatsApp message with everything you need to know about each attendee. You're prepared.

---

## What You Need

- Google Account (Calendar + Gmail access)
- WhatsApp Business Account (to receive briefs)
- OpenAI API Key (for AI summarization)
- Apify Account (for LinkedIn profile scraping)
