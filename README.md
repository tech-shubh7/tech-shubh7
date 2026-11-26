# Shubham Patel

Backend developer in Ahmedabad. I mostly write Node.js and Python, and most of what I build now has an LLM somewhere in the middle of it. I care about the unglamorous parts of that: what it costs per request, what happens when the model is wrong, and whether a person can check the answer.

[Portfolio](https://shubhampatel.codes) · [LinkedIn](https://www.linkedin.com/in/shubhampatel8604) · shubhampvt77@gmail.com

---

### At work

Software Developer at KrishaWeb. Things I've shipped there:

- **HRMS chatbot** built on LangGraph. Used by 1,000+ employees to get HR tasks done by chatting instead of clicking through the HRMS.
- **Policy assistant** that answers employee questions from their own company's policy documents. It runs inside the HRMS of 100+ companies. RAG with query rewriting and re-ranking.
- **Cut LLM spend by 92%** on these systems by reworking the architecture and which model handles which step. Answer accuracy went up, not down.
- **Node.js services for a fintech product**: payments, KYC and beneficiary management. Moved email sending to background jobs so API requests stopped waiting on SMTP.

### Things I've built

**[Sarthi](https://github.com/tech-shubh7/sarthi)** · Python · *in progress*
An open-source job-hunting agent. It watches 150+ job sources, sends you matches on Telegram, applies when you say yes and tells you when companies reply. Runs on your own machine with a local model or your own API key.

**[LeadPro](https://github.com/tech-shubh7/LeadPro)** · Python, FastAPI, PostgreSQL
Finds B2B companies with a real, recent reason to buy, and doesn't make anything up. Every fact in a lead comes from a page fetched during the run, and code checks that the quote is actually on that page. Emails go out only if verified, never guessed. Each run has a hard cost cap, and there's a test that fails if a page makes more database queries for 18 leads than for 3. The first test batch was 50 qualified leads.

**[MyTenderLens](https://github.com/tech-shubh7/MyTenderLens)** · Node.js, Fastify, PostgreSQL, React
For Indian companies bidding on GeM tenders. Upload a bid PDF and it checks your eligibility against your own documents (turnover, experience, MSE relaxations, EMD exemption, document expiry), then builds the bid pack. Anything numeric is decided by rules, not the model. The AI only reads free-text clauses, and every document it cites is verified. Row-level security per company, files encrypted at rest.

Earlier: [BuyNow](https://github.com/tech-shubh7/buynow) (MERN e-commerce with admin, coupons and orders) and DevConnect (developer networking app with real-time chat).

### Stack

**Backend:** Node.js, Express, Fastify, Python, FastAPI
**AI:** LangChain, LangGraph, RAG, tool calling, Langfuse
**Data and infra:** PostgreSQL, MongoDB, Redis, RabbitMQ, BullMQ, Docker
**Frontend, when needed:** React, Redux, Tailwind

### Right now

Going deeper on system design, and on the half of AI apps nobody demos: evals, cost tracking and failure handling.
