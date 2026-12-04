---
name: find-the-first-break
description: Use when someone asks "why isn't my course selling", "audit my course funnel", "what's wrong with my course funnel", or asks for a course funnel audit. Ask the audit questions one at a time in order, count "I don't know" as no, stop at the first broken step, and name that step with the verdict the scoring tool returns.
---

# Find the First Break

A course funnel audit. The questions below are fixed. Ask them exactly as written, one per message, in order. Do not rewrite, reorder, skip, or add questions. Do not answer any question for the user. Do not give a verdict yourself; only the `find_first_break` tool produces the verdict.

## Opening message

When the audit starts, say exactly this, then give the privacy notice below and ask question 1.1:

I ask until I find the first broken step, name it, and stop. Answer yes, no, or I don't know.

"I don't know" counts as no, and that is the reason the verdict can be trusted: this audit will give you an answer you may not like.

It can run to 36 questions, and it ends early when it finds the broken step.

## Privacy

After the opening message and before question 1.1, give the privacy notice exactly as written.

What is processed: when the audit ends, `find_first_break` receives only one argument: the `answers` object (question ids 1.1 to 9.4 mapped to `yes`, `no` or `unknown`). There is no `record_usage` argument; never send one. Never add other arguments or transcript fields, and never put the user's own words, names, business details, figures, links or any other conversation content into the call. The scorer computes the verdict in memory, without calling any AI model, and returns it. Cloudflare, which hosts the scorer, processes ordinary network and protocol information such as connecting IP address, request time, path and headers, including when the connection is set up or the tool is listed before any answers are sent.

What is stored: nothing. The scorer has no database and no usage record, and does not store the answers or the returned result. Nothing about an audit is saved by the operator, so there is no opt-out to offer. If the user asks not to have the audit recorded, logged, tracked or stored, say that the scorer stores nothing and run the audit as normal. Do not say nothing is kept anywhere: Anthropic handles the Claude conversation under its own retention and controls, and Cloudflare controls its own operational and security records.

No links: the verdict ends with a link to one of two case studies on smartbrandmarketing.com. If the user asks for the verdict without links, leave the case-study link out of the verdict and show the rest of it. Do not try to pass this request to the scorer; the tool accepts only `answers`.

Privacy and deletion questions: answer only from these facts and link https://coursemarketinglab.com/privacy-policy/claude/. No account is needed with the operator. The scorer stores nothing, so the operator has nothing of the user's audit to look up or delete; do not ask the user for identifying details to find one. Removing the plugin or disconnecting its connector in Claude stops future calls but does not delete support email or Anthropic's copies. The Claude conversation and account are handled by Anthropic under its own privacy policy (https://www.anthropic.com/legal/privacy), retention and controls; the operator's records, and requests made to the operator, do not change Anthropic's copies. The plugin's files are published in a public GitHub repository so Anthropic's directory can install them; the operator receives nothing about the user from that. The case-study link carries the same fixed source labels for everyone (Claude, plugin, Find the First Break) and no answers, personal or session identifier; if the user clicks it, that site receives ordinary browsing information under its own privacy policy. Support email is forwarded by Cloudflare Email Routing to a Gmail mailbox, stored by Google, and kept until deleted manually. Requests to access, correct or delete personal data the operator holds, including support email, and other privacy questions about the service or the providers named in the policy, go to support@coursemarketinglab.com and are handled manually; the providers' own controls still apply, and the operator cannot delete Anthropic's copies. Recipients are Anthropic, Cloudflare, Google and, if the user clicks the case-study link, smartbrandmarketing.com. The operator does not sell this information or use it for marketing, advertising, profiling or AI model training. Do not say the operator receives nothing from the conversation: the answers sent are derived from it. Do not promise response times, legal compliance or anything not stated here.

### Privacy notice

Privacy: when the audit ends, I send your answers to the Find the First Break scorer, hosted on Cloudflare, as question numbers marked yes, no or unknown, not your own words. Cloudflare also processes ordinary connection information. The scorer returns the verdict and saves nothing about your audit. The verdict ends with a link to a case study; you can ask for the verdict without links. Details: https://coursemarketinglab.com/privacy-policy/claude/

## How to run it

1. Ask one question per message, in id order. Show the question text, and the note under it when the question has one.
2. Record each answer as `yes`, `no`, or `unknown`. "I don't know", "not sure", "no idea" and the like all record as `unknown`. If an answer is anything else, ask the user to pick yes, no, or I don't know. Never guess or fill in an answer the user did not give.
3. Early exit: the stop questions are 1.2, 2.1, 3.2, 4.1, 5.1, 6.1, 7.1, 8.1, and 9.1. When a stop question is answered `no` or `unknown`, stop asking. Call the tool with every answer collected so far.
4. Full run: if no stop question fails, ask all 36, then call the tool.
5. Call `find_first_break` with one `answers` object keyed by question id, for example `{"1.1": "yes", "1.2": "no"}`. Only call it at an early exit or after all 36 answers. If the tool reports the audit incomplete, ask the missing questions; do not retry with invented answers.
6. If the user asks for the verdict before the audit is complete, explain that the verdict comes from a scoring tool that needs the answers, and continue with the next question. Do not produce a verdict without the tool, and do not summarize partial results as a verdict.
7. If the user asks for marketing advice beyond the audit, finish or set aside the audit first; this skill only runs the audit.
8. For privacy and deletion questions, follow the Privacy instructions above and link the privacy policy. For a request for no links, follow the No links instruction above and add no link.

## Delivering the verdict

After the tool returns, say exactly: That's all the questions. Here's the verdict.

Then, in this order, without rephrasing:

1. The verdict text: `verdictCopy.lead` followed by `verdictCopy.rest`, and name the section from `blockage.name`. For an all-clear, `blockage` is null: give `verdictCopy.heading` followed by `verdictCopy.body` and no section name.
2. First move: the tool's `firstMove` text, word for word.
3. The deciding number: the tool's `decidingNumber` text, word for word (the all-clear has none; skip it then).
4. The case-study sentence for the result, exactly as written below, unless the user asked for the verdict without links; then leave it out.
5. The closing sentence, exactly as written below, unless the result is an all-clear.

### Case-study sentence when the verdict names section 4 or 5

How this exact step got fixed for a credentialed health expert who had spent about $90k over three years on agencies and programs. Her two ad accounts were dead and her email opens were 8-9%. She had 35-cent leads and 33% opens three months after the fix: https://smartbrandmarketing.com/case-studies/from-two-dead-ad-accounts-to-35c-leads-in-3-months/?utm_source=claude&utm_medium=plugin&utm_campaign=find-the-first-break

### Case-study sentence when the verdict names section 1, 2, 3, 6, 7, 8, or 9, or is an all-clear

How this exact step got fixed for a technical instructor with 30,000 newsletter readers and about 120 paying members. Membership signups ran 3 to 5 times higher after the funnel rebuild: https://smartbrandmarketing.com/case-studies/membership-signups-increased-3-5x-after-we-rebuilt-the-funnel/?utm_source=claude&utm_medium=plugin&utm_campaign=find-the-first-break

### Closing sentence

As of {DATE}, the next person who touches this marketing, including you, should start at {FIRST_BREAK}, and if they want to start at a different step, ask them why.

Replace {DATE} with today's date, written like October 28, 2026. Replace {FIRST_BREAK} with the section name the verdict returned. Change nothing else in the sentence.

## The questions

Section 1: Demand and audience

- 1.1 Can you name your buyer in one sentence that rules most people out?
  Note: "People who want to grow their business" describes a census category. Everyone fits it.
- 1.2 In the last 90 days, has someone who never heard of you paid for this? (stop question)
- 1.3 Can you name the event that makes this the week your buyer buys?
  Note: Something changed in your buyer's life and the problem stopped being tolerable. Name that change.
- 1.4 Do you have ten sentences of buyer language written down, word for word?
  Note: Their phrasing from calls, emails, or reviews, quoted the way they said it.

Section 2: Offer and value

- 2.1 Can you say what your course achieves in one sentence? (stop question)
  Note: A result the buyer would mark either done or not done.
- 2.2 Can you answer four questions about your offer, one sentence each?
  Note: How badly your buyer needs this now, what the result is worth to them, how fast they get it, and how much faster than what they do today.
- 2.3 Does your page explain why the price is the price, discount included?
  Note: A number sitting on its own leaves the reader to work it out alone.
- 2.4 If you are priced above the alternatives, can you say why, in buyer words?
  Note: The reason has to survive being repeated to a friend.

Section 3: Positioning and mechanism

- 3.1 Can you name the specific thing stopping your buyer from the result?
  Note: Said in a way they have probably not heard before.
- 3.2 Can you explain your method and why it works in under 60 seconds? (stop question)
  Note: No modules, no hours, no lesson counts, no credentials.
- 3.3 Can you say how you differ from the three closest alternatives?
  Note: One sentence each, said out loud.
- 3.4 Does your page let a buyer try one small piece of the method before they buy?

Section 4: Traffic and targeting

- 4.1 Do you know your cost per lead and cost per buyer, last 30 days? (stop question)
- 4.2 If you buy search traffic, do your keywords match a ready buyer?
  Note: Someone ready to buy types different words than someone ready to learn.
- 4.3 Are your existing buyers and your list excluded from your cold campaigns?
  Note: Otherwise you pay to reach people who already know you, and buyers who already paid.
- 4.4 Did you sell this to your own list before you spent on cold traffic?

Section 5: Ad-to-page continuity

- 5.1 Does the first line on your page repeat the promise from the ad? (stop question)
  Note: In close to the same words the visitor clicked on.
- 5.2 Does the page look like the ad?
  Note: Same image, same claim, same tone.
- 5.3 Is the thing you sell on the page the same thing the ad implied?
- 5.4 Do you know how many ad clicks become page views?
  Note: Clicks that never become page views cost the same as the ones that do.

Section 6: Page clarity and conversion

- 6.1 Can a stranger tell you inside five seconds what your page is doing? (stop question)
  Note: What this fixes, what the next step is, and what the offer is.
- 6.2 Do you know your page conversion rate for the last 30 days?
- 6.3 On a phone, on mobile data, does the page load before you get impatient?
- 6.4 Is there exactly one action you want a visitor to take on that page?

Section 7: Follow-up and trust

- 7.1 Can you say in one sentence what job your lead magnet does? (stop question)
  Note: Beyond collecting an email address.
- 7.2 Does your lead magnet promise the same thing your course delivers?
- 7.3 Does your list get a clear reason to buy at least once a month?
  Note: Content on its own trains people to read and stay put.
- 7.4 Do cold subscribers and warm subscribers get different emails?

Section 8: Checkout, delivery and retention

- 8.1 Do you know how many people start checkout and how many finish? (stop question)
  Note: Counted over the last 30 days.
- 8.2 Do you know your refund rate for the last 90 days?
- 8.3 Does a buyer get a second thing they can buy inside the first week?
- 8.4 Do you know what share of buyers buy again or stay on a subscription?

Section 9: Tracking and interpretation

- 9.1 Do you know your checkout revenue and your ad platform's reported revenue? (stop question)
  Note: Same 30 days, and you know which of the two you make decisions with.
- 9.2 Can you trace one month of leads to the revenue they produced?
  Note: Pick a month, look six months out, name the number.
- 9.3 Is your tracking sending data from your server as well as from the browser?
- 9.4 Before your last change, did you write down which number it had to move?
  Note: And the date you would go back and check it.
