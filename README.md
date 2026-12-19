# Simon Harrysson

I build agentic systems: the agents, and the harnesses, evals and guardrails that make them reliable. I run [Harrysson & Company](https://harrysson.co), a small AI consultancy, next to my MSc in machine learning at Linköping University. My thesis in spring 2027 is with Varnish, on caching strategies for AI training.

## Things I've built

- **[Simon Says](https://simonsays.harrysson.co)**: real-time meeting notes. Audio streams to diarized speech-to-text (ElevenLabs Scribe), Claude emits structured edit operations, and a revision-guarded writer applies them to a Google Doc without ever overwriting human edits. Regression-tested with an eval harness that replays recorded meetings, including the AMI corpus, against a simulated speech-to-text server. Next.js, Supabase, 1,400+ commits.
- **[StockRacer](https://stockracer.app)**: a fantasy draft game for the stock market, on the App Store and Google Play. React Native (Expo), a FastAPI backend streaming prices for 800+ stocks, Supabase Realtime, and a draft engine written in SQL.
- **Scholaro**: a scholarship platform with 8,000+ users, where I was CEO and tech lead. Next.js, Postgres and Stripe, plus an autonomous browser agent (Playwright on Modal) that applies for scholarships on a student's behalf.
- **Pocket AI**: a pocket meeting recorder on a XIAO ESP32-S3 with an I2S microphone, in a case I modelled as parametric CAD in Python and 3D-printed. Firmware records to SD and uploads over Wi-Fi to a pipeline that transcribes with speaker labels and summarises with Claude.
- **Balcony traffic counter**: YOLO11n with ByteTrack multi-object tracking, counting line crossings per class and direction for cars, pedestrians and cyclists. Only counts are stored, never video. Being ported to a Raspberry Pi 5 with NCNN.
- **Agentic RAG for LiU AI Society**: retrieval over the society's Google Drive on pgvector with HNSW indexing, and an LLM agent with a planning phase, function calling over ten tools, and guardrails.
- **[Can a CV classifier be made fair?](https://github.com/Simonharrysson/RoBERTa-application-success-classification)**: RoBERTa fine-tuned on 10,174 CVs, with NER-based anonymisation (BERT, DistilBERT, GLiNER compared) and a per-gender audit of every model version. Finding: gender leaks through proxies long after names are removed.
- **[Was that course good?](https://wasthatcoursegood.vercel.app)**: course reviews and a degree-requirement planner for twelve engineering programmes at Linköping University, fed by scrapers that turn the university's curriculum pages into structured data. React, TypeScript, Supabase. [Code](https://github.com/Simonharrysson/wasthatcoursegood)
- **[Hook & Look Golf](https://hooknlook.vercel.app)**: the web platform for the student golf society I founded, which runs tournaments with 100+ players.
- **[Gradient Rush](https://gradient-rush.vercel.app)**: a survival quiz game for my deep learning and big data exams, shipped as a single HTML file with a live leaderboard.

Through my consultancy I also build agents that handle real customer work in production. That code is private.

## Contact

[harrysson.co](https://harrysson.co) · [LinkedIn](https://www.linkedin.com/in/simonharrysson)
