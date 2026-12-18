# Principles from Andy Fang: "How DoorDash Is Building For The Agentic Era"

## 1. Talk to Customers First & Ship a "Good Enough" V1 Fast
- **Start with Real Merchant/User Pain**: Before writing code, talk to hundreds of target users (DoorDash interviewed hundreds of Bay Area merchants and spotted a Palo Alto restaurant owner turning away delivery orders).
- **Bias to Action Over Perfection**: Whip up the simplest possible prototype to validate real demand—DoorDash's V1 ("Palo Alto Delivery") was a static HTML page with PDF menus and a Google Voice number forwarding to the founders' cell phones, built in 45 minutes, and got its first order that day.

## 2. Maximize Learning Velocity (Speed + Direction)
- **Velocity = Speed × Direction**: Moving fast only matters if you are learning which direction leads to product-market fit.
- **Test Multiple Channels Simultaneously ("Just Do All of Them")**: Following Paul Buchheit's YC advice, don't agonize over picking A vs. B vs. C (refrigerator magnets, dorm posters, etc.)—try all of them quickly. Even if ~80% fail, the 20% that work reveal where to double down.

## 3. Develop a Thick Skin, Overcome Imposter Syndrome & Exercise Your Gut
- **Run Through Walls & Don't Fear Failure**: Founders (even 20-year-old CS students with zero sales training) must get comfortable hearing "no" repeatedly and falling flat on their face while pitching and running support.
- **Treat Failed Experiments as Compounding Data**: When 3 out of 4 experiments or a sales pitch fail, that negative signal is still valuable information that compounds over time.
- **Exercise Your Gut to Build Judgment**: Everyone starts with imposter syndrome; you will never learn when to trust your instinct unless you act on it and test it.
- **Start Before Opportunity Costs Climb**: The longer you wait, the higher the personal cost of starting—being a student is ideal because if it fails, you can always return to school.

## 4. Hold a Contrarian, First-Principles Point of View ("Strong Opinions, Loosely Held")
- **Stay Grounded Through Existential Doubt**: When incumbents launch competing products (e.g., Uber Eats) and early employees or executives quit, survive by staying steadfast to a clear, first-principles view of the future.
- **Be Customer-Obsessed, Not Competitor-Obsessed**: You can't beat an incumbent at their own game by believing all the same things they do. Step outside the SF/Twitter hive mind for a reality check.
- **Bet on Overlooked Insights Backed by Data**:
  - *Suburbs over big cities*: Most Americans live in suburbs where rivals weren't looking.
  - *Restaurant selection over 10-minute delivery*: Customers get tired of ordering from just 5 restaurants, even in 10 minutes; signing up more local restaurants directly drove growth.
- **Pick Your Battles**: Hold strong opinions backed by concrete proof points, while learning when to let go ("strong opinions, loosely held").

## 5. Test the Most Existential Hypothesis First (Before Complex Engineering)
- **Avoid the "Cool Tech" Engineer Trap**: Don't spend months building "sexy" dispatch algorithms or payment systems before proving customers actually want the service.
- **Fake the Backend Manually**: DoorDash's existential hypothesis was whether people would order from restaurants that didn't previously deliver—so the founders used Find My Friends and texted each other deliveries manually to prove demand first.

## 6. Adapt to the AI Era: Lean Startup Is Too Slow—Re-Earn PMF Every Quarter
- **Re-Find Product-Market Fit Continuously**: Because AI makes building software dramatically easier for everyone, startups in AI effectively need to re-earn PMF every quarter or risk falling behind.
- **Move Beyond Slow "Janky MVPs"**: Incrementally building a weak MVP, testing for weeks, and slowly iterating is outdated when teams can one-shot prototypes in tools like Claude.
- **Reset Time Expectations**: Compress work that used to take a quarter pre-AI into a few days or a couple of weeks.

## 7. Build Small, High-Agency Teams with High Token Budgets ("AI Trendsetters")
- **Fewer People, Higher Token Budgets**: Small teams move faster by eliminating coordination overhead. Pair lean teams with high AI token budgets.
- **Empower "AI Trendsetters" for Disproportionate ROI**: A small fraction of engineers who stay on top of AI tooling achieve 10x output (e.g., 1 person finishing a multi-engineer quarterly migration in 2 weeks, or porting iOS features to Android solo).
- **Avoid "Token Leaderboards" & Verify Agent Work**: Don't reward meaningless token burn (like pointless background loops). Invest in internal "software factories," proactive security patching, and verification pipelines—such as agents policing PRs and reaching **automerged PRs** once confidence is high.

## 8. Raise the Bar for Enterprise "Build vs. Buy"
- **Deliver Clear, Sustainable Value Above In-House Builds**: Because enterprises can build internal tools much more easily now, startups selling to companies like DoorDash face a higher bar—winning by making onboarding effortless and solving the "last mile" of making AI consistently useful.

## 9. Meet Users in Trusted Contexts & Stay Open on Agent Protocols
- **Maximize Learning Across Agent Surfaces**: Stay open-minded toward external/central agents while also shipping developer-friendly interfaces like **MCP and CLI** to see how partners and users adopt them.
- **In-Product Agents Win Early on Trust & Context**: General-purpose agents often overwhelm average users, whereas DoorDash's built-in ordering agent drives larger basket sizes and greater restaurant diversity because users already trust the app and have their payment, address, and order history there.
