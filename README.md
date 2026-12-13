# AgentUI review: is it legit, what does it cost, and which plan do you actually need? (Full pricing table plus the limits the docs leave out)

AgentUI is a managed AI app builder for internal tools, operated by ARTIFICIAL AGENT LLC, and its cheapest paid plan is $9 a month. An independent public-surface benchmark scored the site 89/100 overall and 25/100 on security, because it serves no Content-Security-Policy and no HSTS header. It suits operations teams that want someone else to build, host and babysit their internal apps. It fits badly for anyone who needs code export, self-hosting, or a security posture they can defend to a compliance team.

Below is every plan with its real price, what year one actually costs, the limits that only appear in billing and help pages, and what the small pile of Trustpilot reviews does and doesn't prove.

## Quick pick before you read the rest

> Most readers land on **Solo at $22.50/mo billed yearly** ($270/yr) if they build alone, or **Builder at $45/mo** ($540/yr) if two people share 10 projects. **Keep it running at $9** only makes sense when the apps already exist and you just need hosting, because it includes zero build credits. If your team is 10 people, read the audit-log section before you pay for Team.
>
> 👉 [Compare AgentUI plans and open the free trial](https://app.agentui.ai/signup?ref=U4D72BSW)

## Every AgentUI plan, price and seat limit

AgentUI sells flat plans sized by members and projects, each with a monthly credit allowance. Yearly billing takes 10% off. The table below covers all six published tiers plus Enterprise.

| Plan | Price (yearly / monthly billing) | Members · Projects · Credits | What's capped or missing | Get started |
| --- | --- | --- | --- | --- |
| Keep it running | $9/mo ($108/yr at the listed rate) | 3 apps, 3 members, 1,000 records, **0 credits** | No build credits, so you can host but not generate | [Take the $9 hosting tier](https://app.agentui.ai/signup?ref=U4D72BSW) |
| Solo | $22.50/mo yearly · $25/mo monthly | 1 member, 5 projects, 90 credits | One seat only | [Start on Solo at $22.50/mo](https://app.agentui.ai/signup?ref=U4D72BSW) |
| Builder | $45/mo yearly · $49.99/mo monthly | 2 members, 10 projects, 200 credits | Two seats only | [Pick Builder for two seats](https://app.agentui.ai/signup?ref=U4D72BSW) |
| Team (10) | from $88/mo yearly · $99.99/mo monthly | 10 members, 400 credits | **No audit logs on this tier** | [Open a 10-seat Team trial](https://app.agentui.ai/signup?ref=U4D72BSW) |
| Team (25) | Quoted, not published | 25 members, 1,000 credits | Audit logs kept 7 days | [Ask about the 25-seat tier](https://app.agentui.ai/signup?ref=U4D72BSW) |
| Team (50) | Quoted, not published | 50 members, 2,000 credits | Audit logs kept 7 days | [Ask about the 50-seat tier](https://app.agentui.ai/signup?ref=U4D72BSW) |
| Enterprise | Custom quote | Private deployment, SSO, dedicated support engineer | Pricing and deployment region undisclosed | [Request Enterprise pricing](https://app.agentui.ai/signup?ref=U4D72BSW) |

Two things in that table decide most purchases. Seats and projects are hard caps, not soft ones, so a two-person team that needs a third login jumps from Builder to a Team quote. And Keep it running is a hosting plan, not a builder plan. If you sign up for $9 expecting to describe an app and watch it appear, you'll be asked to move up before the first screen renders.

## Credits, audit logs and deployment, side by side

The pricing page compresses a lot into small print. This is the same information unpacked.

|  | Keep it running | Solo | Builder | Team (10) | Team (25/50) | Enterprise |
| --- | --- | --- | --- | --- | --- | --- |
| Monthly credits | None | 90 | 200 | 400 | 1,000 / 2,000 | Not stated |
| Credit unit price | $0.40 | $0.28 | $0.25 | $0.25 | $0.25 | Not stated |
| Audit log retention | Not stated | Not stated | Not stated | **None** | 7 days | Unlimited |
| SSO | No | No | No | Not listed | Not listed | Yes |
| Private deployment | No | No | No | No | No | Yes, method undisclosed |
| Dedicated support engineer | No | No | No | No | No | Yes |

The credit price ladder is worth pausing on. A credit costs $0.40 on Keep it running, $0.28 on Solo and $0.25 on Builder and Team. Since Keep it running includes no credits at all, the $0.40 rate applies to top-ups on a plan that can't build anything on its own.

## What the first year actually costs

Yearly billing saves 10%, which sounds like a rounding error until you run the numbers on the mid tiers:

- **Solo:** $270/yr yearly vs $300/yr monthly. You keep $30.
- **Builder:** $540/yr yearly vs $599.88/yr monthly. You keep $59.88.
- **Team (10):** $1,056/yr yearly vs $1,199.88/yr monthly. You keep $143.88.
- **Keep it running:** $108/yr at the listed $9 rate. AgentUI doesn't publish a separate annual price for this tier, so treat the 10% as unconfirmed here.

The bigger cost driver isn't the subscription, it's when the credits get spent. Credits are consumed only while the AI is generating screens, logic or workflows. A published app that people log into every day does not burn credits. AgentUI's own estimate is that 90 credits produce roughly 5 to 9 app screens, and it says spending is heaviest in a project's first months because that's when all the generation happens.

That changes the budget conversation. A Solo plan at $270 a year with 90 credits covers a small internal tool built once and then left running. A team that keeps rebuilding and iterating will run through 400 Team credits faster than the calendar suggests, and AgentUI does not state outright that extra credits on paid plans are sold at the listed per-credit rates.

👉 [Start on the plan whose credit allowance covers your first build](https://app.agentui.ai/signup?ref=U4D72BSW)

## Limits that aren't on the pricing page

These come from AgentUI's own help centre and pricing footnotes, plus an independent feature assessment. None of them are dealbreakers for every buyer. Several are dealbreakers for specific ones.

**The 10-person Team tier has no audit logs.** This is the sharpest contradiction in the product. AgentUI markets governance as a core strength, with role-based users, a compliance officer role and a global record of who changed what. That record starts at 25 seats and is kept for 7 days. On Enterprise it's unlimited. At 10 seats there's nothing.

**There is no SDK and no published API reference.** AgentUI ships a CLI that returns JSON for every command, so an outside coding agent such as Claude Code or Cursor can query an app's database and invoke functions without a human relaying output. That's a real workflow. It isn't an integration platform, and the help centre's API section sits behind a login.

**The builder model is unnamed.** AgentUI doesn't say which models power the builder, offers no model selection and no bring-your-own-key. The OpenAI, Claude, Gemini and Bedrock integrations serve the apps you build, not the AI that builds them.

**No approval step before AI changes commit.** AgentUI's human team reviews generated tools as part of the service, but the assessment found no point where the customer signs off on the AI's changes before they go live.

**No self-hosting and no region choice.** Apps run on AgentUI's hosting, optionally on your own domain. Enterprise adds private deployment, and AgentUI doesn't say where or how that runs. If data residency is a requirement you have to satisfy in writing, this is where the conversation ends.

**SOC 2 is a badge, not a document.** The site shows a SOC 2 certified badge, states GDPR compliance and runs a trust center. The report itself isn't public.

**The trial ends and your apps pause.** There's no free plan. When the trial finishes, apps stop until you pick a plan, and they're kept for 60 days.

👉 [Check the current trial terms and pick a plan before your apps pause](https://app.agentui.ai/signup?ref=U4D72BSW)

## How much should you trust the 89/100 and the 4.4 stars?

The 89/100 comes from legit.show, which ran a deterministic seven-frame benchmark against AgentUI's public surface on 18 November 2026. It placed the site in the top 26% of 20,955 measured sites and 10th of 19 no-code app builders. The frame scores:

- Performance 96
- Accessibility 100
- Security **25**
- Privacy 100
- Reliability 100
- Standards 100
- Discoverability 100

The security score isn't a black box. The benchmark recorded no Content-Security-Policy and no HSTS, plus cookies and scripts loading with no consent prompt. It also recorded a valid HTTPS certificate, 114 ms to first byte on a real Lighthouse run, a proper 404 for unknown routes, three of three sampled routes reachable, a reachable privacy policy, structured data, a sitemap, an OpenGraph image and a canonical URL.

Read that as a description of the marketing site's headers, not a penetration test of the apps you build. Still, a vendor selling governance to operations teams while shipping without a CSP is telling you where security sits on its roadmap. Teams with a security review process should expect to explain the 25.

The Trustpilot picture is thinner than the 4.4 rating suggests. Eleven reviews total, ten in the last 12 months, and Trustpilot itself flags that the company has no recent history of asking for reviews, so the sample may not be representative. A 4.4 from 11 unprompted reviews is a signal, not proof.

What the reviews do show, consistently, is human support. One reviewer who had tried seven AI builders describes every one of them looping on small bugs and breaking more things, with AI-driven support that took days. On AgentUI they got a welcome email from the co-founder offering direct help and offering to have something built by a human using their credits, then had a stuck issue fixed before they finished making coffee. Another names a support contact, Nessim, as responsive. A non-programmer says their new app saves the team 2.5 working days a week. A developer compares it to wiring Railway and Cloudinary together by hand and says debugging here means finding the real problem rather than regenerating and hoping.

Treat all of that as user comment, not measured performance. AgentUI's own marketing claims 67% better process efficiency, builds 2.3 times faster than custom development and 44% less budget overage. Those are vendor figures with no independent verification behind them.

## Who should not buy AgentUI

**Hobby projects.** The $9 plan includes no credits, so the real entry point for building anything is Solo at $22.50/mo yearly. If you want to make one toy app with no return, that's a recurring cost for a maybe.

**Developers who want the code.** There's no export path and no self-hosted install. If your plan is to prototype here and hand the code to a dev team, this is the wrong tool.

**Compliance teams with a checklist.** Private SOC 2 report, strict security headers, named deployment region, approval gates on AI changes: AgentUI doesn't publish any of these today.

**Ten-person teams that need an audit trail.** You'd be paying for Team and getting less governance than the marketing implies.

The alternative pattern is the one that reviewer described from the other side: a coding agent plus your own services. It's more wiring and more of your time, and you own the result.

## FAQ

**Is AgentUI legit?**
Yes as a company. It's operated by ARTIFICIAL AGENT LLC at 8 The Grn Num 21639, Dover, 19901, United States, reachable at info@agentui.ai, with terms and privacy pages on the domain. It's privately held and describes itself as independent. The SOC 2 badge is on the site; the report isn't public, so "legit" here means a real operating business, not a verified certification you can audit.

**Is there a free plan?**
No. There's a free trial, and when it ends your apps pause and are kept for 60 days.

**How long is the trial, 7 days or 14 days?**
AgentUI's own pages disagree. One landing page says "7-day trial. Credits included to build your first app." Third-party pricing records and other pages say 14 days. Both readings were live in late 2026, so confirm the term at signup rather than budgeting around either number.

**How do credits work?**
They're spent only while the AI generates screens, logic or workflows. Apps in production don't consume them. 90 credits is roughly 5 to 9 app screens by AgentUI's estimate, and spending clusters in a project's first months. The per-credit price falls from $0.40 on Keep it running to $0.25 on Builder and Team.

**What should a small team watch for?**
Two things: seat caps, since Builder covers only two members, and the missing audit logs on the 10-person Team tier.

## Before you pay

Match the plan to the constraint that actually binds you:

- Hosting existing apps only → **Keep it running, $9/mo**.
- One person building → **Solo, $22.50/mo yearly**.
- Two people, up to 10 projects → **Builder, $45/mo yearly**.
- 25 seats or more and you need any audit trail → **Team 25 upward**, since 10 seats has none.
- Private deployment and SSO → **Enterprise**, and get the deployment details in writing, because AgentUI doesn't publish them.

Then confirm two things at signup: whether your trial is 7 or 14 days, and whether your chosen tier has the audit log you need. Everything else on this page is published and checkable.

👉 [Start your AgentUI trial and confirm the current plan terms](https://app.agentui.ai/signup?ref=U4D72BSW)
