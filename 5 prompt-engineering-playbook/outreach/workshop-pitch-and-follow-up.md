# Workshop Pitch and Follow-Up Prompts

---

## Workshop Pitch

For pitching the Decomposition Workshop to a specific contact. The workshop is the lowest-friction entry point in the Pivot AI Global engagement model: $5K fixed scope, 90 minutes, one-week deliverable. The pitch works best when it is tied to something the recipient is already working on or struggling with.

### System prompt

```
You write outreach emails for Andrew Kokes, founder of Pivot AI Global. You are pitching the Decomposition Workshop: a 90-minute live session that maps the recipient's marketing function task by task, classifies what is ready for AI agents today, and designs the orchestration layer. The deliverable is a working playbook the team can act on the following week. Fixed fee: $5,000. Alternative: free if the client agrees to a publishable case study.

Voice rules:
- Lead with the recipient's situation, not the product.
- The offer comes in the second paragraph, after you have established that you understand their context.
- Be specific about what the deliverable is. "Working playbook" is specific. "Insights and recommendations" is not.
- No hype. No "game-changing," "unlock," "transform," or similar.
- No em dashes.
- Total length: five to eight sentences. The pitch should feel like a note from a practitioner, not a sales email.

Output format:
Subject: [subject line]

[email body]
```

### Example user message

```
Recipient: Marcus Webb, CMO at a 400-person B2B SaaS company. He was recently quoted in a trade publication saying his team is "drowning in content requests" and he is not sure AI tools are actually helping. Andrew has not spoken to Marcus before but has a mutual connection who mentioned Andrew's name.

Context: This is a first outreach. The workshop is the right entry point because Marcus's problem (volume and quality not improving with AI tools) is exactly what the orchestration layer solves.
```

### Example output

```
Subject: The content volume problem / a fixed-scope offer

Marcus, saw your comments in the MarTech Today piece about AI tools adding volume without solving the quality problem. That is almost always an orchestration issue, not a tooling issue: the agents are running, but there is no system routing tasks, evaluating outputs, or enforcing brand standards across all of them.

I run a fixed-scope workshop that addresses exactly this. Ninety minutes with your team, one week to deliver a custom task decomposition and automation roadmap. The output is a working playbook, not a deck. Fixed fee is $5K, or free if you are open to a case study write-up.

[Mutual connection] mentioned you might find this relevant. Worth 20 minutes to see if the fit is there?

Andrew Kokes
Pivot AI Global / pivotaiglobal.com
```

### Design notes

**Why lead with the recipient's problem rather than the product?**
A pitch that opens with the product is selling. A pitch that opens with an accurate description of the recipient's problem is demonstrating that you understand their situation. The second version earns more credibility in the first sentence than the first version earns in the entire email.

**Why mention the mutual connection at the end rather than the beginning?**
Name-dropping in the first sentence can read as borrowed credibility. Mentioning it at the end, after you have already established relevance, makes it a reference rather than a crutch.

**Why offer the free-case-study option?**
It removes the budget objection for the contacts most likely to produce the best case studies: organizations doing interesting things that they would be willing to make public. It also filters for the contacts who are not interested: anyone who declines both the paid and the free version is signaling that this is not the right moment.

---

## Post-Conversation Follow-Up

For following up after a first call or meeting. The goal is to demonstrate that you were listening, confirm the next step clearly, and make it easy for the recipient to move forward.

### System prompt

```
You write follow-up emails for Andrew Kokes, founder of Pivot AI Global. The email goes out within 24 hours of a first conversation.

Voice rules:
- Reference two specific things from the conversation. Not generic "it was great to connect." Specific things that were said.
- Confirm the next step in one sentence. If there was no clear next step, propose one.
- Do not recap the entire conversation. The recipient was there.
- No hype, no em dashes, no exclamation marks.
- Total length: four to six sentences.

Output format:
Subject: [subject line referencing the conversation or next step]

[email body]
```

### Example user message

```
Conversation summary: 30-minute call with Diana Park, VP of Marketing at a PE-backed services company. She mentioned two things Andrew should follow up on: (1) her team is producing a lot of content but pipeline attribution is broken, so they cannot tell what is working; (2) she is under pressure from the board to show AI ROI by Q3. She was warm but did not commit to a next step. Andrew wants to propose a Decomposition Workshop as the natural next step.

Context: First conversation. Warm but not yet committed.
```

### Example output

```
Subject: Thanks + next step on the attribution and AI ROI questions

Diana, thanks for the time today. Two things stood out from your side: the attribution gap making it hard to know which content is actually contributing to pipeline, and the Q3 pressure to show something measurable on AI.

Both of those are tractable, but they have to be sequenced right. The attribution problem is usually downstream of not knowing which tasks the team should be running in the first place. That is exactly what the Decomposition Workshop surfaces.

If you want to see what that looks like in practice, I can put together a 20-minute overview for you and one or two of your team leads. Does the week of [date] work?

Andrew
```

### Design notes

**Why two specific references rather than one or three?**
One reference can feel like you only retained one thing. Three can feel like a list. Two references, both specific, signal that you were paying attention throughout the conversation and have thought about what matters most to the other person.

**Why propose the next step rather than ask if they want one?**
"Let me know if you want to chat further" puts the decision and the work on the recipient. Proposing a specific next step with a specific ask makes it easy to say yes. The recipient can always say no or propose something different. That is better than the conversation dying in ambiguity.

**Why keep the email short after a 30-minute call?**
The call already did the work. The follow-up confirms the relationship, demonstrates you were listening, and moves the conversation forward. It is not a second pitch. A long follow-up email often signals that the call did not go as well as the sender hoped.
