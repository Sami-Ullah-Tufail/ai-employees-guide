---
layout: post
title: "AI agent human approval"
description: "How to require human approval before AI agents send email, pay bills or change records: which actions to gate, what a request shows, how to avoid fatigue."
canonical_url: https://www.morrowos.com/answers/ai-agent-human-approval
---

An approval step is the point where an agent stops and asks. It has done the research and drafted the action, and a person decides whether it happens. Done well, it costs the approver seconds and protects the company from the mistakes agents will make. Done badly, it becomes a queue nobody reads.

## What is human in the loop in agentic AI?

Human in the loop means a person is part of an agent's process at defined points, usually right before actions with consequences. The agent does the gathering, reasoning and drafting; the person makes the final call on anything that leaves the building or changes the books.

In AI workflows the same idea shows up as a step that pauses until someone approves. The workflow might start from a new email or a new deal, run several steps on its own, and then wait at "send reply" or "update stage" for a person.

## Which agent actions should need approval?

Anything that sends, pays, creates, changes or deletes. Reading, searching, summarising and drafting can run without approval because nothing outside the agent's workspace changes.

Concrete examples that should wait for a person:

- An email reply to a customer drafted in Gmail.
- A message posted to a shared Slack channel or sent to someone outside the company.
- A bill payment, refund or new invoice in QuickBooks.
- A deal stage change or contact update in the CRM.
- A calendar invitation sent on someone's behalf.
- Deleting or archiving anything.

Spend is part of this. A spend limit lets an agent pay for small things, such as a data lookup, up to a set amount before it has to ask. Starting that limit at zero is sensible.

## What should an approval request show?

The exact action, the exact content and the reason. An approver should see the full email text and the recipient, or the field, old value and new value, along with the sources the agent used. A one-line summary such as "update deal" is not enough to judge.

Good approval requests also show how risky the action is, so a routine reply and a change to a payment run do not look the same. The approver should be able to approve, reject, or edit and then approve, and every decision should land in the audit log with their name on it.

## Does human in the loop defeat the point of agentic AI?

No. It moves where people spend their time. The agent does twenty minutes of research and drafting, and the person spends half a minute checking the result. That is still most of the time saved, with a person accountable for each outcome.

The comparison people search for, human in the loop vs agentic AI, sets up a choice most businesses do not need to make. Agentic AI decides the steps; human approval governs the few steps that commit you. [Can AI agents make decisions?](https://www.morrowos.com/answers/can-ai-agents-make-decisions) goes further into where that line sits.

## How do you avoid approval fatigue?

Route each request to the person who owns that work, keep requests specific, and widen an agent's freedom only where its record justifies it. A sales lead should approve sales emails; a finance lead should approve payments. Nobody should approve everything.

Practical habits that keep the queue short:

- Approve in batches at set times, which suits agents that work overnight. [Running agents around the clock](https://www.morrowos.com/answers/how-to-run-ai-agents-24-7) covers that pattern.
- Review rejected and edited drafts weekly and add the missing context, so the same mistake stops coming back.
- Relax approval for one narrow action type at a time, after weeks of clean approvals, and keep it on for anything involving money or customers.

The controls behind this are covered in [how to control what an AI agent can do](https://www.morrowos.com/answers/how-to-control-what-an-ai-agent-can-do).

## How approval works in Morrow

In Morrow, reads run on their own and every action that would send, pay, create, change or delete waits for a person to click Apply or Deny. Higher-risk changes are flagged as needing a careful look. Each agent has a spend limit, and new agents start at $0. Approval routing and permission groups decide who sees which requests, and every decision is written to the audit log. The same Apply or Deny step is used when you hire an agent: Morrow proposes the role, its access and its limits, and a person confirms.

## Getting started

Pick one agent and list the actions it can take. Mark each one as read, draft or commit, and require approval on every commit. To see the approval flow on your own tools, [book a 15-minute demo](https://www.morrowos.com/demo).

---

Originally published on [Morrow](https://www.morrowos.com/answers/ai-agent-human-approval). Morrow gives companies AI employees that work in their own tools: [morrowos.com](https://www.morrowos.com).
