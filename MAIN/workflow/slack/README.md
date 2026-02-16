# Topic Monitoring Dashboard

## The Problem

**Scenario:** You need to stay updated on industry trends, competitor news, or specific technologies relevant to your business. Right now you're manually checking websites and news feeds every day, scanning dozens of articles just to find the 2-3 that actually matter. You want your team informed, but you don't have time to read everything. You need a system that automatically finds relevant articles, summarizes them, and sends only the important ones to your team.

**What Gets Solved:** This workflow monitors multiple RSS feeds 24/7, filters articles by relevance using AI, scrapes the full content, summarizes each one, and posts summaries directly to Slack. Your team gets important industry updates delivered automatically without you doing any work.

---

## How It Works End-To-End

**Start:** Workflow runs every 15 minutes.

**Step 1 → Load Feed URLs**  
Reads a Google Sheet with your list of RSS feed URLs (news sites, blogs, industry publications).

**Step 2 → Check What You've Seen**  
Looks at a second Google Sheet tracking articles already processed, to avoid duplicates.

**Step 3 → Get New Articles**  
Fetches new articles from the RSS feeds since the last check.

**Step 4 → Filter for Relevance**  
AI analyzes each article headline and preview. Checks if it matches your interests (e.g., "AI in healthcare"). Irrelevant articles are logged and skipped. Relevant ones move forward.

**Step 5 → Get Full Article Content**  
Uses Jina AI to scrape the complete article text from the website.

**Step 6 → Create Summary**  
AI reads the full article and creates a professional summary with:
- Headline as clickable link
- Key points as bullet list
- Why it matters to you
- Relevant context

**Step 7 → Post to Slack**  
Posts the formatted summary to your chosen Slack channel. Your entire team sees it in real-time.

**Step 8 → Record in Sheet**  
Logs the article in your tracking sheet with: URL, summary, relevance, timestamp, publication date.

**End:** Your Slack channel fills with only the articles that matter. No manual reading, no wasted time.

---

## What You Need

- Google Account (Sheets for feed URLs + article tracking)
- Slack Workspace (to receive summaries in a channel)
- OpenAI API Key (for filtering and summarization)
- Jina AI Account (free tier available, for web scraping)
