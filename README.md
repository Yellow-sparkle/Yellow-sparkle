### 👋 Hi, I'm Kate

Product Manager in Zurich 🇨🇭 with 15+ years in FinTech, fraud and risk at UBS, J.P. Morgan and Credit Suisse.

I build AI products end to end: **problem → PRD → working, tested software**, with an evals-first approach.

**How I build**
- Define the problem, write the PRD and set the business rules
- Design LLM evaluations: golden test sets, judge models and grounding checks
- Keep humans in the loop for high-stakes actions
- Ship working prototypes in days, not months

**Projects**
- 🛡️ [Seller Shield](https://github.com/Yellow-sparkle/seller-shield): AI dispute assistant for small PayPal sellers (PayPal AI Hackathon). Built solo in ~1 week, 21/21 golden test cases passed
- 🔎 [Job Ad Checker](https://github.com/Yellow-sparkle/job-ad-checker) · [live demo](https://yellow-sparkle.github.io/job-ad-checker/): paste a job ad or recruiter message, get a scam and ghost-job verdict with every warning quoted from the ad. Rules set the verdict, the LLM can only add quoted evidence. Worst of 3 runs: 0 false alarms on 56 real normal ads, 65/65 golden test cases, 8/10 scams caught on an unseen batch (both misses fixed)
- 🕵️ [Fraud Alert Investigator](https://github.com/Yellow-sparkle/fraud-alert-investigator): an agent that investigates a suspicious card transaction and recommends escalate, dismiss or needs more info, with the SQL query behind every number. Built with Claude Code, MCP and DuckDB on simulated card data. On 50 unseen alerts: 21/25 frauds caught (84%) vs 16/25 for rules and a logistic regression, at about the same precision; 50/50 notes passed an automatic number check; about 1.5 cents per alert

**Tools:** Claude · Claude Code · MCP · Python · SQL · DuckDB · Next.js · TypeScript · REST APIs

📫 Open to AI product roles in tech and FinTech

🔗 [LinkedIn](https://www.linkedin.com/in/katesmith-ai) · [Devpost](https://devpost.com/katezhukova)
