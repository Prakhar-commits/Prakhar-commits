# Prakhar Bansal

**Software Engineer (SDE-2) at [Growthz](https://growthz.ai)** · Backend, AI systems & cloud infrastructure · India

I build products end to end, from user research and UI through AI pipelines to production infrastructure on AWS and GCP. Most of my work is on decision engines, ad-platform data, and LLM-powered products. I like problems where the right answer isn't obvious and getting it wrong is expensive.

[Portfolio](https://prakhar.is-a.dev) · [LinkedIn](https://www.linkedin.com/in/prakhar-bansal-dev/) · [Résumé](https://prakhar.is-a.dev/resume.pdf) · [prakharb56@gmail.com](mailto:prakharb56@gmail.com)

---

### What I'm working on

- **Thrive**: a CPA-optimization decision engine I built and run solo (~40k lines, Python/FastAPI). It has rule families you can test independently, a resolver for conflicts between levers, and an audit trail for every recommendation. An ML and optimization layer (LightGBM CVR models plus a PuLP linear program) sits on top, and it falls back to deterministic rules when there isn't enough data.
- **Wildcard**: the ad-platform integration layer, where I'm the #2 contributor in a 9-person repo. I've integrated 7 platforms end to end: Apple Search Ads, Amazon, Reddit, Snapchat, LinkedIn, Meta and Bing. That includes a full-funnel service that joins ASA, AppsFlyer and SKAN data.
- **Video ad pipeline**: a serverless pipeline on GCP Cloud Run and Cloudflare R2 that produces about 1,000 videos a day for a client with nine-figure annual Meta ad spend. It spreads the work across 10 Business Managers and 60 ad accounts, and backs off automatically when Meta's rate limits get close.
- **Infrastructure**: AWS (ECS Fargate, RDS, S3) provisioned with Pulumi. I cut AWS spend by about 30% while keeping 99% uptime.

### Products

| Product | What it does | Stack |
|---|---|---|
| [**rightcontent.ai**](https://rightcontent.ai) | Turns a URL and keywords into content written for 6 channels (Reddit, Instagram, Amazon A+, LinkedIn, X, blogs), with one-click publishing. I'm the sole engineer and designer. | Next.js, Python, LLMs, AWS |
| [**growthz.ai**](https://growthz.ai) | Marketing automation from start to finish: site scraping, AI-generated ad creatives that match the brand, campaign management, and analytics across Meta, Google Ads, DV360, LinkedIn, Reddit and ASA. | Python, LLMs, Next.js, AWS |

### Tech

**Languages:** Python · TypeScript · JavaScript · Java · SQL
**Backend:** FastAPI · NestJS · Node.js · SQLAlchemy · Prisma · GraphQL
**Frontend:** Next.js · React · React Native · Tailwind CSS
**Data & ML:** Postgres · DuckDB · Parquet · pandas · LightGBM · PuLP / OR-Tools · LLM pipelines
**Cloud & Infra:** AWS (ECS Fargate, RDS, S3, SQS, Lambda) · GCP (Cloud Run, Cloud Tasks, Cloud SQL) · Cloudflare R2 · Pulumi · Docker · GitHub Actions

### Previously

- **Mindcase**, AI Full Stack Developer Intern (2024): migrated the backend from Supabase to Azure with Prisma, and worked on GenAI document generation.
- **Avanti Fellows**, Software Developer Intern (2023–24): built a quiz creator and a college predictor in Next.js.
- **Google Summer of Code, JdeRobot** (2023): built a cross-platform Electron desktop app with a Dockerized backend.

**Recognition:** Winner of Smart India Hackathon 2023 · Winner of Solving for India Hackathon 2023 (Google Cloud × AMD × GFG) · Code 4 GovTech 2023 cohort
**Education:** B.Tech in Computer Science, SRM Institute of Science and Technology (2024)
