# Interviews and job search
 
Resume in weeks 2 and 24, applications from week 21, loops in Phase 6. Back to the [master plan](./00-master-plan.md).
 
## 1. Week 1 actions
 
1. Get your notice period and the buyout and early-release policy in writing from HR or the policy portal.
2. Start a tracker with these columns: company, role, level, source, referrer, date applied, stage, next step, compensation band, notes.
3. Write down your current fixed pay, variable pay and any retention or joining-bonus clawback, with dates.
 
## 2. Resume
 
**Rules:**
 
- One page.
- Title line: "Software Engineer, Java backend, 4 years".
- Every bullet has an action, the technology and a result with a number. Use only numbers you can defend.
- Describe client work generically: "a European financial-services client", not the name.
- Claim only what you did yourself. Interviewers go deep on every line.
- Put projects after experience, each with a link and one measured result.
 
**Structure:**
 
1. Summary in two lines.
2. Skills in four groups: languages and frameworks; data and messaging; cloud and delivery; AI.
3. Experience, newest first, four to six bullets.
4. Projects.
5. Education and certifications.
 
**Bullets to build from your real work.** Fill in the numbers:
 
- API gateway releases: how many proxies, how many production releases, any rollback, any downtime.
- Migration or routing work: what moved, how traffic was switched, how it was verified.
- Automation: time saved per release, errors prevented.
- AI-assisted tooling: what it does, what guardrails it has, who uses it.
- Backend services: endpoints, traffic, latency improvements, incidents fixed.
 
**Versions:** v1 in week 2 (experience only). v2 in week 24 (with both projects and their numbers).
 
## 3. Applications and referrals
 
College tier matters mostly at resume screening. A referral gets the resume read by a person, so referrals are your main channel.
 
**Weekly targets from week 21:**
 
- 10 applications through LinkedIn and Naukri, using the last-24-hours filter.
- 5 referral requests.
- 2 recruiter conversations.
 
**Referral message:**
 
> Hi [name], I'm a Java backend engineer with four years of experience in Spring Boot, Kafka and API gateway work for a financial-services client. I'm applying for [role, job ID] at [company]. My resume and two project links are attached. Would you be willing to refer me? I'm glad to share anything else you need.
 
Send it to alumni of your college, former colleagues who moved, and engineers on the hiring team.
 
**Order of companies:** practice tier first, then target tier, then stretch tier. Do not spend a stretch-tier attempt on your first loop; several large companies make you wait months before re-applying.
 
## 4. Notice period
 
- State your real notice period. Background checks compare it with your relieving letter.
- Ask each company early: "Can you wait 90 days, or do you offer a notice buyout?"
- Larger companies and GCCs tend to be more willing to wait than start-ups. Confirm with each recruiter before investing in the loop.
- Ask your manager about early release only after you have a written offer.
- Resign only on a written offer with compensation, level and joining date.
- Resigning without an offer has worked for some people, but the downside is severe. Consider it only with six months of expenses saved and interviews already converting.
- Keep interviewing during the notice period. A second offer is your strongest negotiating tool.
 
## 5. Interview rounds and what each tests
 
| Round | Tests | Prepared by |
|---|---|---|
| Online assessment | Two or three problems under time pressure | [02-dsa.md](./02-dsa.md) |
| DSA, one or two rounds | Problem solving and communication | [02-dsa.md](./02-dsa.md) |
| Java and Spring | Depth in what you use daily | [01-java-backend.md](./01-java-backend.md) |
| LLD or machine coding | Object modelling and working code | [03-lld.md](./03-lld.md) |
| HLD | Structured thinking and trade-offs | [04-system-design.md](./04-system-design.md) |
| Project deep dive | Whether you really built it | [06-projects.md](./06-projects.md) |
| Hiring manager | Ownership, judgement, fit | Section 6 below |
| HR | Motivation, compensation, notice | Sections 4 and 8 |
 
GenAI-focused roles often replace the DSA rounds with a discussion of what you built: RAG pipelines, hallucination, memory, latency, MCP, guardrails, testing, metrics and cost. Use [05-genai.md](./05-genai.md).
 
## 6. Behavioural stories
 
Write eight stories from your real work in this shape: situation in two sentences, your task, what **you** did in four or five steps, the measured result, what you learned. Two minutes each.
 
| # | Story | Typical question |
|---|---|---|
| 1 | Hardest production issue you fixed | "Tell me about a difficult bug." |
| 2 | A release that went wrong and how you recovered | "Tell me about a failure." |
| 3 | A trade-off you made under time pressure | "Tell me about a decision with incomplete information." |
| 4 | Something you improved without being asked | "Tell me about taking ownership." |
| 5 | A disagreement with a teammate or lead | "Tell me about a conflict." |
| 6 | Something you learned quickly to deliver | "Tell me about learning something new." |
| 7 | Pushing back on a requirement or deadline | "Tell me about saying no." |
| 8 | Helping someone else succeed | "Tell me about mentoring." |
 
Each story should be reusable for two or three questions. For Amazon, map each story to its leadership principles and prepare two stories per principle.
 
**Questions to prepare word for word:**
 
1. Tell me about yourself. — 90 seconds: current role, two achievements, why this role.
2. Why are you leaving? — pull towards product ownership and depth; nothing negative about your employer or client.
3. Why this company?
4. What is your biggest weakness? — a real one, with what you are doing about it.
5. Where do you want to be in three years?
6. Tell me about a time you received hard feedback.
7. What would your manager say you need to improve?
8. Describe a time you missed a deadline.
9. What are you most proud of?
10. Do you have questions for us?
 
**Questions to ask them.** These also help you avoid joining a team with poor work:
 
- What does the team own, and what did it ship last quarter?
- What would my first three months look like?
- How old is the codebase, and what is the stack?
- How are on-call and production incidents handled?
- How is performance assessed at this level?
 
## 7. Mock interviews
 
- Three mocks before the first real interview: one DSA, one HLD, one LLD.
- From week 25, one full mock every weekend.
- Use a peer, a mock-interview platform, or record yourself and review the recording.
- After every mock and every real interview, write down within 24 hours: the questions, where you hesitated, what you would say now.
 
## 8. Compensation and negotiation
 
**Before any number is discussed:**
 
- Ask for the level. Compare the offer with that level's band, not with a percentage on your current pay.
- Know your three numbers: walk-away, target, and opening ask.
 
**When asked for your expectation:**
 
> "I'm looking for compensation in line with the band for this level. Could you share the range for the role?"
 
If pressed, give a range whose bottom is your target.
 
**Compare offers year by year:**
 
| Component | Check |
|---|---|
| Fixed pay | What reaches your account each month |
| Variable pay | Percentage, and what was actually paid out in recent years |
| Joining bonus | Amount and clawback period |
| Stock | Total grant, vesting schedule, whether the company is listed |
| Notice buyout | Whether they reimburse it |
| Relocation | Amount and conditions |
 
Vesting schedules differ. Levels.fyi reports that Amazon's main schedule vests 5%, 15%, 45% and 35% over four years, so years one and two depend on the sign-on bonus.
 
**Negotiating:**
 
- A competing written offer moves the number more than any argument.
- Negotiate after the offer is made, not during interviews.
- Ask once, clearly, with a reason: a competing offer, the level's band, or a specific cost such as buyout.
- Get the final offer in writing before you resign.
 
## 9. Choosing between offers
 
Pay is one factor. The first product-company job sets up the second switch, where the senior bands (₹75 LPA and above) become reachable.
 
Weigh:
 
1. The work: the stack, the age of the codebase, what the team owns.
2. The level and title, because the next employer maps you from it.
3. The manager and team.
4. Fixed pay and total pay over two years.
5. Company stability.
6. Location and working arrangement.
 
## 10. After you join
 
- Stay at least 18 to 24 months and ship something you own.
- Keep one DSA problem a week and one design a month so the skills stay warm.
- Keep a running note of achievements with numbers for the next resume.
