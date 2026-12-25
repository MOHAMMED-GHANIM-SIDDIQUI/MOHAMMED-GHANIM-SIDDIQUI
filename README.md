# Mohammed Ghanim Siddiqui

**Forward Deployed AI Engineer | AI Automation Engineer** · New Delhi, India

I work inside a client's business, find the manual process that costs it time, and build the AI tool that replaces it.

[LinkedIn](https://www.linkedin.com/in/mohammed-ghanim-siddiqui-/) · [LeetCode](https://leetcode.com/u/MOHAMMED-GHANIM-SIDDIQUI/)

## Current work: Birkan Engineering

I am the only engineer on this project, for a glass and solar manufacturer, through OpenAnalyst (10x.in). Since May 2026 I have delivered 30+ tools, from process mapping to launch, staff training and support.

The code and data are private, so this table shows what each system does and how it is built.

| System | What it does | How it is built |
|---|---|---|
| **WhatsApp outreach** | Sends approved templates, tracks delivery, handles opt-outs and feeds a call queue for sales. 4,200+ messages sent. | n8n, WhatsApp Cloud API, Google Sheets |
| **Gate attendance** | Records worker entry and exit at the factory gate. 3,600+ entries and exits since 14 November. | JavaScript, Google Apps Script, append-only event log, safe retries, role-based access, 136 automated tests |
| **Document control** | Creates quotations, proforma invoices and test certificates, with approvals and version history. | Structured JSON records, duplicate checks, content hashes, PDF output |
| **Order Studio** | Turns a PDF or scan into an editable production order that a person reviews. | PDF text extraction, OCR, review step before export |
| **HR screening** | Compares resumes with a job description and shows the evidence. HR makes the decision. | Evidence kept separate from the score; old results marked stale when inputs change |
| **Solar data** | Collects generation readings from 75 plants. | Automated collection by plant and date, with gaps shown |
| **Glass Academy** | Trains staff in English, Hindi and Hinglish. [Open it](https://birkan-hr-workflow.openanalyst.com/glass-training-module) | Interactive web course with saved progress |

### Design rules I follow

- **Add, never overwrite.** A correction is a new event, so the history stays.
- **Retries must be safe.** The same request ID never creates a second record.
- **A person reviews uncertain results.** Scans, resumes and certificates are checked before use.
- **A failed update never replaces a good one.** The last checked version stays live.
- **Show the gap.** A missing reading is shown as missing, not as zero.

I direct AI coding agents (OpenAI Codex and Claude Code), and I own the design, testing and rollout.

## Agent plugins

At OpenAnalyst I tested the AI agent product, traced MCP and plugin faults, and moved 5 agent plugins onto it. The largest, for glass orders, has 14 tools with validation and health checks.

## Open source

| Project | What it does | Stack |
|---|---|---|
| [Constitution RAG chatbot](https://github.com/MOHAMMED-GHANIM-SIDDIQUI/RAG_MODEL) | Answers questions from the Constitution of India and shows its sources | LangChain, FAISS, Hugging Face, Groq, Streamlit |
| [AI Caption Studio](https://github.com/MOHAMMED-GHANIM-SIDDIQUI/real-time-img-caption-gen-BLIP) | Captions images, video and live camera frames | BLIP, PyTorch, OpenCV, Streamlit |
| [Customer Intelligence](https://github.com/MOHAMMED-GHANIM-SIDDIQUI/customer-intelligence-platform) | Customer segments, churn risk and spend forecast | scikit-learn, Streamlit |
| [DSA journal](https://github.com/MOHAMMED-GHANIM-SIDDIQUI/DAILY-_DSA_Q_LEETCODE) | 430+ documented solutions, grouped by pattern | Python, C++ |

## Before this

- **Data Science Subject Matter Expert, 1to10x** (Apr 2025 – Jan 2026): 1,800+ live sessions in Python, SQL, Excel, Tableau and machine learning
- **AI Intern, Prodigal AI** (Sep – Dec 2024): RAG document question answering
- **Data Scientist Intern, Prutor.ai** (Jul – Aug 2024): data cleaning and validation for SATHEE, a government learning platform
- **B.Tech, Industrial Internet of Things**, USAR, GGSIPU (2021 – 2025), CGPA 8.87

## Tools

n8n · WhatsApp Cloud API · REST APIs · webhooks · Google Apps Script · Python · JavaScript · SQL · C++ · LangChain · FAISS · MCP · OCR · Power BI · Tableau · Git
