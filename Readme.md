# College Policy RAG Agent
### n8n Agentic Workflow — Instant Answers from College Policy Documents over Telegram

---

## Problem Statement

**Who is the user:** Students and college staff who need quick answers about college rules and regulations — attendance, exams, fees, placements, re-evaluation, leave policies, and more.

**Pain point:** Our college has multiple policy documents stored as PDFs. When a student needs to find something — say, the minimum attendance requirement, or whether they can apply for a re-exam — they have to open multiple PDFs, scroll through dense pages of text, and even after all that, they're not always sure they found the right answer. It's frustrating, time-consuming, and nobody reads those documents properly anyway.

**What this workflow solves:** Instead of digging through PDFs manually, students just message a Telegram bot — by text or even a voice note — and instantly get a precise answer with a citation telling them exactly which policy document the answer came from. The whole college policy library lives in a vector database, and the AI retrieves only the relevant parts to answer each question.

**Why it matters:** Policy information should be accessible to everyone, not just people who have the patience to read 50-page PDFs. This makes college policies actually usable.

---

## How It Works — Big Picture

This workflow has **two completely separate pipelines** running on the same n8n canvas:

```
PIPELINE 1 — Data Ingestion (run once, or whenever policies are updated)

Manual Trigger
      ↓
Fetch All Files from Google Drive Folder ("all college Policy")
      ↓
Loop Over Items (one PDF at a time)
      ↓
Download File (binary PDF)
      ↓
Extract Text from PDF
      ↓
Code in JavaScript
(chunk text into 800-char pieces with 150-char overlap,
 call Gemini text-embedding-004 API per chunk,
 attach metadata: file_name, chunk_index, processed_at)
      ↓
Supabase Vector Store — INSERT
(stores chunk_text + embedding vector + metadata into "documents" table)
      ↓
Loop back for next file → repeat until all PDFs are processed


PIPELINE 2 — Live Query (always-on, triggered by Telegram messages)

Telegram Trigger (webhook — listens for new messages)
      ↓
Switch Node (route by input type)
      ↙                    ↘
Voice message           Text message
      ↓                       ↓
Get File               Edit Fields
(download audio        (extract message.text
 from Telegram)         into { text: "..." })
      ↓
Transcribe a recording
(Gemini 2.5 Flash audio model
 converts voice note → text)
      ↓
Edit Field VR
(normalise transcribed text into { text: "..." })
      ↓
      └──────────────────────┘
                  ↓
             RAG Agent
       (Gemini 2.5 Flash LLM
        + Knowledge Base tool → Supabase vector search
        + Memory tool → conversation window of 20 turns)
                  ↓
        Send a text message
        (Telegram — reply to user's chat)
```

---

## Node-by-Node Explanation

### Pipeline 1 — Data Ingestion

#### 1. Manual Trigger
Starts the ingestion pipeline on demand. This is run once to load all college policy PDFs into the vector database. The canvas sticky note also mentions this can be swapped for a **Google Drive Trigger** so that whenever a new policy PDF is added to the folder, it gets ingested automatically — no manual re-run needed.

#### 2. Fetch the Files — Google Drive
Lists all files inside the Google Drive folder named `"all college Policy"` (folder ID: `1BjE8ArnyqrZLXdmJwLwohwf20eTI5f-O`). Returns every file's metadata including IDs. Uses `returnAll: true` so no policy document is skipped.

#### 3. Loop Over Items1 — Split in Batches
Iterates through every file one at a time. Once a PDF is processed and stored in Supabase, the loop picks up the next file. This prevents memory overload and keeps the pipeline reliable even when there are many policy documents.

#### 4. Download File — Google Drive
Downloads each PDF as binary data using its file ID. This binary is passed directly to the text extractor in the next step.

#### 5. Extract from File
Built-in n8n node. Reads the binary PDF and extracts all text into a `text` field. Completely deterministic — no AI here. Just raw text extraction.

#### 6. Code in JavaScript — Chunking + Embedding (AI + Deterministic)
This is the heart of the ingestion pipeline. It handles two distinct tasks:

**Chunking (deterministic):**
- Splits the full extracted policy text into chunks of **800 characters** with **150 characters of overlap** between consecutive chunks
- The overlap is important — it ensures that a sentence that falls across two chunk boundaries is still fully captured in at least one chunk, so nothing gets lost during retrieval
- Respects word boundaries by splitting at the last space before the 800-char mark, so words are never cut in half

**Embedding (AI):**
- For every chunk, calls the **Gemini `text-embedding-004` API** using n8n's `$request()` function
- The API returns a 768-dimensional vector — a list of numbers that captures the semantic meaning of that chunk
- If an embedding call fails for a particular chunk, the error is logged and the chunk is stored with an empty vector rather than crashing the entire pipeline

**Metadata stored with each chunk:**
```json
{
  "file_name": "Attendance_Policy.pdf",
  "chunk_index": 3,
  "processed_at": "2026-05-18T10:30:00.000Z"
}
```

**Output per chunk passed to Supabase:**
```json
{
  "chunk_text": "Students must maintain a minimum of 75% attendance in each subject...",
  "embedding": [0.023, -0.041, 0.087, ...],
  "metadata": { ... }
}
```

#### 7. Supabase Vector Store — INSERT
Stores every chunk into the `documents` table in Supabase along with its embedding vector and metadata. This table is what gets searched later when a student asks a question.

Subnodes connected to this node:
- **Default Data Loader** — formats the document input correctly for the vector store
- **Embeddings Google Gemini1** — provides the embedding model reference for insert-time indexing

---

### Pipeline 2 — Live Query via Telegram

#### 8. Telegram Trigger
A webhook that fires every time someone sends a message to the bot. Configured to listen for `message` updates. Captures `chat.id` (to reply back to the right person), `message.text`, and `message.voice`.

#### 9. Switch Node — Input Type Router
Checks what kind of message was received and routes it to the correct branch:

| Condition | Branch | What it means |
|---|---|---|
| `message.voice.file_id` exists | **Voice** | Student sent a voice note |
| `message.text` exists | **Text** | Student typed a question |

Purely deterministic logic — no AI involved in this routing decision.

#### 10. Get a File (Voice branch)
Downloads the voice message audio file from Telegram using its `file_id`. Returns raw audio binary for transcription.

#### 11. Transcribe a recording (AI)
Uses **Gemini 2.5 Flash** with audio input capability to convert the voice note into text. The model handles different accents and natural spoken language well. Output lands in `content.parts[0].text`.

#### 12. Edit Field VR
Normalises the transcription result into a clean `{ text: "..." }` object — the same shape expected by the RAG Agent. This is what merges the voice path with the text path.

#### 13. Edit Fields (Text branch)
For plain text messages, simply maps `message.text` into `{ text: "..." }`. Identical output format to the voice branch so both flow into the RAG Agent the same way.

#### 14. RAG Agent (AI — the core of the system)
**Type:** n8n AI Agent node

**LLM:** Gemini 2.5 Flash (via `lmChatGoogleGemini` subnode)

**Memory:** Buffer Window Memory — retains the last **20 turns** of conversation, keyed per user by their Telegram `chat.id`. So if a student asks a follow-up question like *"what about for lab sessions specifically?"* — the agent already knows what they were asking about.

**Tool:** Knowledge Base (Supabase Vector Store in `retrieve-as-tool` mode) — the agent decides when and how many times to query the knowledge base. It can search multiple times per question if the first retrieval isn't complete enough.

**How the agent behaves:**
- **Memory-first** — checks past conversation memory before hitting the vector DB. If the same question was asked before, it returns the stored answer directly for speed
- **Never speculates** — if the answer isn't in the knowledge base, it says so clearly instead of making something up
- **Never asks follow-up questions** — gives a direct answer even if the question is a bit vague
- **Always ends with a citation** — every response ends with the exact policy document it used, so students can verify for themselves

**The SOP the agent follows internally:**
1. Check memory for a matching past answer → if found, return it directly
2. If not in memory, search the Knowledge Base (can search multiple times)
3. Construct a clear, concise answer from the retrieved policy content
4. Always append a citation: `Citation: [Policy Name: Section Title]`
5. If nothing relevant is found, return: *"The information required to answer this question is not available in the provided knowledge bases."*

#### 15. Send a text message — Telegram
Sends the agent's answer back to the student's Telegram chat using their `chat.id`. Attribution footer is turned off for a clean, readable reply.

---

## AI vs Deterministic Steps

| Node | Type | Why |
|---|---|---|
| Fetch the Files | Deterministic | Google Drive API call — no reasoning needed |
| Loop Over Items | Deterministic | Batch control flow — pure iterator |
| Download File | Deterministic | File download — just an API call |
| Extract from File | Deterministic | PDF text extraction — rule-based parser |
| Chunking logic (Code node) | Deterministic | Fixed chunk size, overlap, word boundary splitting |
| Embedding API call (Code node) | AI | Neural model converts text meaning into vector space |
| Supabase insert | Deterministic | Database write |
| Telegram Trigger | Deterministic | Webhook listener |
| Switch node | Deterministic | Checks if `voice.file_id` or `message.text` exists — string check |
| Get a File | Deterministic | Telegram API download |
| Transcribe a recording | AI | Speech-to-text requires audio language understanding |
| Edit Field / Edit Field VR | Deterministic | Field remapping — data transformation only |
| RAG Agent | AI | Semantic retrieval, policy reasoning, answer generation, citation |
| Send a text message | Deterministic | Telegram API call |

---

## Agentic Practices Demonstrated

- **Clear agent role** — the RAG Agent has one responsibility only: retrieve the right policy content and answer with a citation. It doesn't handle ingestion, routing, or message delivery.
- **Structured outputs** — every response follows a fixed format ending with a Citation line. Consistent and trustworthy.
- **Tool use** — the agent uses the Knowledge Base as a callable tool, and can invoke it multiple times per query until it's satisfied with the retrieved content.
- **Memory** — Buffer Window Memory with 20-turn context window per user enables natural multi-turn conversations without the student having to repeat context.
- **Routing / branching** — the Switch node deterministically separates voice and text inputs before any AI step runs.
- **Multi-modal input** — handles both typed messages and voice notes, making it accessible even for students who prefer speaking over typing.
- **Memory-first efficiency** — checking memory before querying the vector DB reduces Supabase calls and speeds up repeated questions.
- **Fallback handling** — clearly defined response when no answer is found in the KB, instead of hallucinating a policy that doesn't exist.
- **Chunking with overlap** — the 150-char overlap between chunks prevents policy information from being lost at chunk boundaries during retrieval.

---

## Tech Stack

| Tool | Purpose |
|---|---|
| n8n | Workflow orchestration |
| Google Drive | Stores all college policy PDFs |
| Gemini `text-embedding-004` | Generates semantic embedding vectors during ingestion |
| Gemini 2.5 Flash (LLM) | Powers the RAG Agent for answer generation |
| Gemini 2.5 Flash (Audio) | Transcribes Telegram voice messages to text |
| Supabase (pgvector) | Vector database — stores and searches policy chunks |
| Telegram Bot API | Student-facing chat interface |

---

## Setup Instructions

### Prerequisites
- n8n instance (cloud or self-hosted)
- Google Cloud project with Gemini API enabled
- Supabase project with `pgvector` extension and a `documents` table set up
- Telegram Bot token (create one via @BotFather)
- Google Drive folder containing your college policy PDFs

### Step 1 — Supabase Table Setup
Run this in your Supabase SQL editor before doing anything else:

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE documents (
  id bigserial PRIMARY KEY,
  content text,
  metadata jsonb,
  embedding vector(768)  -- Gemini text-embedding-004 outputs 768 dimensions
);

CREATE INDEX ON documents USING ivfflat (embedding vector_cosine_ops)
  WITH (lists = 100);
```

### Step 2 — Import the Workflow
- In n8n → Workflows → Import from file
- Upload `College_Policy_RAG_Agent.json`

### Step 3 — Connect Credentials

| Node | Credential needed |
|---|---|
| Fetch the Files, Download File | Google Drive OAuth2 |
| Embeddings Google Gemini1 | Google Gemini (PaLM) API key |
| gemini-2.5-flash (LLM subnode) | Google Gemini API key |
| Transcribe a recording | Google Gemini API key |
| Embeddings Google Gemini (retrieval) | Google Gemini API key |
| Supabase Vector Store (insert + retrieve) | Supabase URL + API key |
| Telegram Trigger, Get a file, Send a text message | Telegram Bot token |

### Step 4 — Update the Google Drive Folder ID
- Open the `Fetch the Files` node
- Replace `1BjE8ArnyqrZLXdmJwLwohwf20eTI5f-O` with your own Google Drive folder ID
- This folder should contain all your college policy PDFs

### Step 5 — Update the Gemini API Key in the Code Node
- Open the `Code in JavaScript` node
- Replace the `GEMINI_API_KEY` value at the top with your own Gemini API key
- *(Recommended: store it as an n8n environment variable instead of hardcoding)*

### Step 6 — Run Ingestion
- Execute the Manual Trigger to ingest all policy PDFs
- Wait for all files to loop through — check your Supabase `documents` table to confirm rows are appearing with chunk text and embedding vectors

### Step 7 — Activate and Test
- Toggle the workflow to **Active** so the Telegram webhook starts listening
- Open your Telegram bot and ask a policy question — you should get an answer with a citation within seconds

---

## Sample Interactions

**Student asks (text):**
> What is the minimum attendance required to sit for exams?

**Bot replies:**
> Students must maintain a minimum of 75% attendance in each subject to be eligible to appear for the end-semester examination. Students falling below 75% may be detained from appearing in the exam.
>
> Citation: [Academic Regulations Policy: Attendance Requirements]

---

**Student asks (voice note):**
> *"Can I apply for re-evaluation of my answer sheet?"*

**Pipeline:** Voice note → Telegram download → Gemini transcription → RAG Agent → Telegram reply

**Bot replies:**
> Yes, students can apply for re-evaluation within 7 days of the result declaration. The application must be submitted to the examination cell along with the prescribed fee. Only one re-evaluation per subject is permitted per semester.
>
> Citation: [Examination Policy: Re-evaluation and Grievance Procedure]

---

**Student asks:**
> What happens if I have a backlog in more than 2 subjects?

**Bot replies:**
> The information required to answer this question is not available in the provided knowledge bases.

*(Clean fallback — no hallucination)*

---

## Repository Structure

```
/
├── README.md                            ← This file
├── College_Policy_RAG_Agent.json        ← n8n workflow export (import this into n8n)

```

---
