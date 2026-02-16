# Document Q&A Assistant

## The Problem

**Scenario:** You have hundreds of documents stored in the cloud—PDFs, reports, policies, contracts, meeting notes. When someone asks you a question, you have to manually search through files, find the right document, open it, scan through it to find the answer. For a 50-page contract or a 200-page report, this takes hours. You need a way to upload documents once and then instantly get answers to any question asked about them.

**What Gets Solved:** This workflow automatically reads all your documents, creates a searchable index, and powers a chatbot that answers any question by instantly finding the right information and citing sources. Upload once, search forever.

---

## How It Works End-To-End

**Start:** Upload a document to Supabase.

**Step 1 → Document Detection**  
System detects new PDFs or text files in storage.

**Step 2 → Extract Text**  
- PDFs: Extracts all text content
- Text files: Reads directly
- Creates one continuous text document

**Step 3 → Split Into Chunks**  
Breaks document into 500-word pieces so search is precise (doesn't return the whole document).

**Step 4 → Create Search Index**  
Converts each chunk into a mathematical summary (embedding) that represents its meaning. This allows instant searching.

**Step 5 → Store in Database**  
All chunks and their embeddings go into Supabase Vector Database. Records the document as processed.

**---**

**User Asks a Question:** 

**Step 6 → Convert Question**  
Transforms your question into the same mathematical format.

**Step 7 → Search Database**  
Instantly finds the top 5-10 document chunks most relevant to your question.

**Step 8 → Generate Answer**  
AI reads only the relevant chunks and generates a clear, direct answer.

**Step 9 → Return with Sources**  
Sends answer back with citations showing where information came from.

**End:** You have an instant answer with sources. No manual searching.

---

## What You Need

- Supabase Account (for storage + vector database)
- OpenAI API Key (for embeddings + AI responses)
- Your documents uploaded to Supabase Storage
