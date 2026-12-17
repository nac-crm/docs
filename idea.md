# The idea

nac is planned, not built. This page says what problem it is for and how we mean to tackle it.

## The problem

Follow one request through a typical small organisation. It is noted by phone and typed up later. It is forwarded twice, and nobody replies. It is copied into three spreadsheets, and none is complete. Then it waits on a desk while the one person who knows about it is on leave.

Nobody has been careless. There is no single place for the request to live, so every handover is a chance to lose it.

## Why sales software doesn't fix it

Many customer systems are built to win sales. They ask, "Will this person buy?", and move people one way, towards a purchase.

Helping people works differently. The question is, "What do they need, and by when?" One person may be linked to family, documents, a partner agency and a legal deadline. A sales funnel has no good place for those.

## What we want to do instead

![A bridge over a river. A request, drawn as an amber cube, comes in, gets an owner, is watched by a clock and is recorded. In the water below, another request sinks.](pictures/01-bridge.png)

The amber cube is a request. On the bridge, four things happen to it:

1. It **comes in**, once, whichever way it was sent.
2. It gets an **owner**: one named person, with a named cover.
3. It is watched by a **clock**, which reminds the owner while there is still time.
4. It is **closed with a record** of who asked, who helped, what was done and when.

In the water below, the same request hops from an email to a spreadsheet and sinks.

## Two choices behind the design

**A small core, with parts that can change.** The record of people, cases, deadlines and history should stay steady. Forms, rules, messages and reports change often, so they sit around the core, where one can be replaced without disturbing the rest.

**Look before building.** We plan to start with a short check: map one process, talk to the people who do the work, and write a plain report. Then the organisation decides whether to go ahead, fix something first or stop. If a ready-made product would do the job, the report should say so.

## What we don't know yet

We wrote four stories and played each one through on paper, day by day, to see where the design broke. It broke in several places, and we changed it. But we wrote both the stories and the rules, so that shows only that the design makes sense on paper.

We don't know how often people ask twice because nobody replied. We don't know whether reminders help when the real problem is too few staff. Only people who do this work can tell us, so [please do](https://github.com/nac-crm/crm/issues/new/choose).

Next: [read a story](README.md#four-stories), or see [what is inside the bridge](design.md).
