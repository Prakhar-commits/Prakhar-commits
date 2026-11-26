## Hey, I'm Prakhar <img src="https://emojis.slackmojis.com/emojis/images/1643515023/10521/meow_code.gif" width="26" />

Software engineer at [Growthz](https://growthz.ai). I usually own a product from start to finish: I talk to the people who will use it, design the screens, build the backend and the AI parts, and then keep it running in production.

I like problems where the right answer isn't obvious and getting it wrong costs real money. Lately that means deciding where an ad budget should go, working out why a campaign stopped converting, and pushing a thousand videos a day through an API that would really prefer I didn't.

[Portfolio](https://prakhar.is-a.dev) · [LinkedIn](https://www.linkedin.com/in/prakhar-bansal-dev/) · [Email](mailto:prakharb56@gmail.com) · [Résumé](https://prakhar.is-a.dev/resume.pdf)

---

### A little more about me

```python
prakhar = {
    "role": "SDE-2 @ Growthz",
    "based_in": "India",
    "code": ["Python", "TypeScript", "JavaScript", "Java", "SQL"],
    "stack": {
        "backend":  ["FastAPI", "NestJS", "Node.js", "SQLAlchemy", "Prisma", "GraphQL"],
        "frontend": ["Next.js", "React", "React Native", "Tailwind CSS"],
        "data_ml":  ["Postgres", "DuckDB", "Parquet", "pandas", "LightGBM", "PuLP"],
        "ai":       ["LLM pipelines", "Prompt engineering", "Gemini"],
        "cloud":    ["AWS", "GCP", "Cloudflare R2", "Pulumi", "Docker"],
    },
    "into": ["decision engines", "ad-platform data", "AI products", "infra that stays quiet"],
    "ask_me_about": ["ML that knows when to fall back", "ad platform APIs", "cutting cloud bills"],
    "currently": "making Thrive smarter without making it harder to trust",
}
```

### What I've been building

- **Thrive**: a decision engine that tells marketers what to change in their campaigns, and explains why. I built it on my own, so I own every bug in it too. It began as a set of rules. Now an ML model and a small optimizer sit on top, and it goes back to the rules whenever the model isn't confident. I care a lot about that fallback. A system that can say "I don't know" is more useful than a clever one that can't.

- **[rightcontent.ai](https://rightcontent.ai)**: give it a URL and it writes posts for Reddit, LinkedIn, Instagram, Amazon and more, each in the style that platform expects. I'm the only engineer and also the designer, so the button colours are my fault as well.

- **Ad-platform plumbing**: I've connected seven ad platforms (Meta, Apple Search Ads, Amazon, Reddit, Snapchat, LinkedIn and Bing) into one pipeline. Along the way I formed strong opinions about how ad platforms handle authentication, and I'm happy to share them.

- **A video factory**: a serverless pipeline that pushes about 1,000 ad videos a day to Meta. It slows itself down before Meta's API makes it.

- **The cloud bill**: I cut our AWS spend by about 30% with no downtime. That's one of my favourite kinds of win.

### How I like to work

```python
while building:
    understand_what_is_actually_broken()   # before writing any code
    make_the_boring_path_reliable()        # before the clever one
    log_why_every_decision_was_made()
    ship(); watch(); fix()
```

### Tools I reach for most

<img src="https://skillicons.dev/icons?i=py,ts,fastapi,nestjs,nextjs,react,postgres,aws,gcp,docker,githubactions&perline=11" alt="Tech I use" />

### Before this

I did Google Summer of Code with JdeRobot and interned at Avanti Fellows and Mindcase. During my CS degree at SRM I also won a couple of hackathons: Smart India Hackathon, and Google's Solving for India.

### Say hi

I'm always happy to talk about decision systems, ad tech, side projects, or why your Meta API calls keep getting rate-limited. The easiest way to reach me is [email](mailto:prakharb56@gmail.com).
