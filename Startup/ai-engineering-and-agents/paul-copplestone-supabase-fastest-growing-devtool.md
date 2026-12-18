# Principles from "How Supabase Became One Of The Fastest Growing DevTool Companies In The World" (Paul Copplestone)

## 1. Persist Through Early Failures & Incubate Your Real Bet
- **Startups Die When Founders Give Up, Not Just When Cash Runs Out**: Having done two prior VC-backed startups before Supabase, Copplestone notes that startups rarely die simply from running out of money—they die when founders give up or split over direction before finding product-market fit [2, 3, 4].
- **Use Bridge Roles to Incubate Your True Calling**: When joining a second startup as CTO for two years, Copplestone was transparent that he wanted to build a dev-tools/database company—using that time to help launch the business while incubating Supabase until the timing was right [4, 5].

## 2. Spot Trends Early & Bet on Neutral, Game-Theoretic Standards
- **Build a "Sixth Sense" in Developer Watering Holes**: Reading Hacker News and Show HN ~3 times a day built a sharp instinct for emerging developer trends—spotting that Postgres was gaining momentum well before it became the most popular database [6].
- **Bet on Community-Owned Standards Over Proprietary Lock-In**: Applying game theory to a 50-year horizon, Copplestone wagered on **Postgres** because no single company owns it—meaning everyone contributes to it, and every hyperscaler is forced to offer the best Postgres, creating an unstoppable flywheel and instant credibility [6, 7].

## 3. Nail Positioning, Target Compounding ICPs, & Earn Trust Steadily
- **Position Against a Clear, Familiar Anchor**: Launching as "Real-time Postgres" on Hacker News didn't take off; switching the tagline to **"Open-source Firebase alternative"** immediately clicked with developers [7, 8].
- **Pick an ICP Whose Growth Compounds Yours**: Databases expand naturally while you sleep whenever your customers' businesses succeed [8, 9]. Targeting fast-growing, venture-backed startups (YC companies—now >60% of every batch) turned small initial users into large accounts [9].
- **Earn Credibility Patiently & Ignore Press Outliers**: Even in YC, almost no batchmates trusted Supabase at first (only ~1 company) [9, 12]. Trust grew as larger startups ran on Supabase (~$1M ARR in year 1 → ~$7.5M ARR in year 2)—a reminder to ignore extreme press outliers ("$0 to $100M in a month") [12, 13].

## 4. Commit to Open Source Authentically & Counter-Position Hyperscalers
- **Make Open Source a Philosophy, Not Just a Tactic**: Supabase went open source because both co-founders genuinely loved open source and building communities [8].
- **Give Everything Away (Keep Only Billing/Hosting Spaghetti Private)**: Rather than gating enterprise features behind paid flags, Supabase open-sourced the entire product—withholding only the messy, billing-coupled code for hosting millions of databases for security reasons [10].
- **Defend Against Cloud Giants With an Integrated Stack**: Unlike standalone databases (Redis, Elasticsearch) that hyperscalers could easily host and monetize, Supabase counter-positioned against AWS RDS/Aurora with an integrated stack of tools that are hard to orchestrate together [10, 11].
- **Listen to Loud Critics—Then Use Judgment**: The loudest voices will always complain about pricing or not being "open-source enough"; listen to them, but use independent judgment because you can't please everyone [11, 12].

## 5. Obsess Over Developer Experience & Time-to-Value
- **Meet Developers Where They Live**: Poll and listen to your community continuously across Reddit, X/Twitter, and Hacker News to know what developers actually want [14].
- **Benchmark and Compress Time-to-Value**: Timing AWS RDS at ~8.5 minutes to launch, connect, and insert a row, Supabase set a goal of under 1 minute and drove it down to **~5 seconds** [14, 15].
- **Evolve Time-to-Value From Speed to "One-Shot" Reliability**: For AI agents, Time-to-Value is no longer just seconds—it is **one-shot completion** with as little user input and reprompting as possible [15, 16].

## 6. Invest in Free Product Over Marketing & Ride the Agentic Shift
- **Give Away Free Databases Instead of Buying Ads**: Supabase spends virtually nothing on marketing, preferring to give free databases to developers [20]. Unlike paid ads—where user intent and activation drop—the AI/vibe-coding wave drove users, conversion, and activation *all* up and to the right simultaneously [19, 20].
- **Don't Dismiss Early "Toy" AI Use Cases—Build Platform Infrastructure**: Early Lovable and Bolt apps looked small, sparking internal debate over whether they would ever grow or if Supabase should build its own Lovable [16, 17]. Instead, Supabase doubled down on **Supabase for Platforms**—serving both AI app builders launching millions of databases and enterprise innovation labs needing governed, secure multi-database fleets [17, 18, 19].
- **Redesign DX for Agents (CLIs, MCPs, Declarative Schemas, & Branching)**: Developer experience evolved through three phases: click-around dashboard → SQL editor & chat → **CLIs, MCPs, Infrastructure-as-Code schemas in Git, and full-stack branching** so coding agents (60–90% of new database launches) can spin up and evolve entire environments from intent [21, 22].
- **Win Agent Distribution With Open-Source Footprint & "Vibes"**: You can't rely on luck to become one of ~3 default LLM choices; earn word of mouth, make agent integration effortless, benefit from open-source community data (Reddit/GitHub), and build distinct "vibes" that developers prefer even over hyperscalers [22, 23, 24].

## 7. Stay Grounded After Mega-Rounds: Money Serves the Job to Be Done
- **Money Will Not Solve Your Problems**: Even after raising $500M at a $10B+ valuation, treat capital strictly as fuel in service of the job to be done—not a reason to change your strategy [1, 25, 26].
- **Cash Doesn't Guarantee Victory (Good News for Startups)**: If cash alone won markets, AWS would have crushed Supabase; knowing money isn't enough keeps big companies grounded and lets scrappy startups win on other vectors [1, 26].
- **Understand Shifting Investor Dynamics**: Early/hedge-fund investors may barely pay attention when a check is small, whereas late-stage investors focus intensely on public-market returns as you scale [27].

## 8. Go All-In on Written, All-Remote Culture (Never Half-Ass Hybrid)
- **Commit 100% to Remote—No Hybrid Half-Measures**: Operating with 360 people across 60+ countries and zero offices only works if you don't half-ass it with a hybrid split [28].
- **Write Everything Down to Unlock a Multi-Year AI Memory**: Writing every decision down in Slack and Notion from day one gives Supabase's internal AI agents **6 years** of company memory and operating principles, whereas most companies' agents only know the last 6 months [28, 29].

## 9. Focus on Hard "Operate-Stage" Problems Over Easy "Build-Stage" Clones
- **Move Beyond the Crowded "Build Stage"**: Many new AI startups are easy to replicate because they only solve the initial build stage ("prompt me an app") [29, 30].
- **Solve Hard "Operate-Stage" Problems (Self-Driving Databases)**: The durable frontier is operating software once it's built—building **self-driving databases** that handle scaling, security, and patching automatically so teams never wake up at night to an outage [30].
