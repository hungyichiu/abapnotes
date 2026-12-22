---
title: "Who survives the AI wave? From requirements to testable code: 3 weeks became 2–3 days"
description: The fittest in the AI era aren't the strongest developers but the ones who keep adjusting how they work. On my ABAP projects, going from requirement talks to a spec to testable code used to take at least 3 weeks; now it takes 2–3 days. The bottleneck has moved from me to how fast other people can absorb the documents. Ends with one first step you can try yourself.
keywords: [AI workflow, functional specification, ABAP development, survival of the fittest, requirements gathering, Claude Skills]
tags: [AI, 規格書, 工作方法]
lang: en
created: 2026-12-17
status: evergreen
area: public
publish: true
source:
  - "[[DG-AI浪潮與適者生存]]"
---

By Chris Chiu, SAP ABAP developer. Published 2026-12-23. 中文版：[[ai-wave-who-adapts|AI 浪潮下，誰是適者？]]

## TL;DR

In the AI era, the fittest aren't the people who write the best code. They're the people who keep changing how they work.

When I started using AI in 2025, all it could do was summarize meeting notes, and it did that badly.

By late 2026, the same piece of work, from requirement talks to a functional spec to code I can test, went from at least 3 weeks to 2–3 days.
What's left of those days is mostly waiting for other people to read what I sent.

## Scope

- This is my own experience on ABAP development work, not a study. "3 weeks" and "2–3 days" are rough numbers.
- It covers small and mid-sized custom requirements, such as one report or one interface. AI does not shorten cross-department sign-offs or test scheduling on large projects.
- The Skills mentioned below are instructions I wrote for Claude myself, not an off-the-shelf product.

## What is the AI wave hitting?

AI hits like waves, one after another, against ideas and results people have built up over centuries.

Math, economics, security, food, the lab, daily life: a lot of what we took for granted has to be looked at again.

Security is one I ran into myself.
When I learned RFC, authorization got a passing mention.
Now I have to go back and check whether our remote-enabled Z function modules check authorization at all ([Does your remote-enabled Z function module check authorization?](https://hungyichiu.github.io/abapnotes/abap/remote-enabled-fm-authority-check), Traditional Chinese).

Of all the areas AI is shaking up, this post sticks to the one I know best: writing functional specs.

## What did a functional spec used to cost?

At least 3 weeks, and most of it went into repeating the same work.

1. Walk through the whole process in the system, then dig through documentation.
2. Fold what users said in the requirement interviews into the spec.
3. Once the research was done, the writing was its own headache: draft, discuss, revise, reissue, discuss again, reissue again.
4. After enough versions, I would fix A and forget B.

## How do I write a spec with AI now?

AI takes the first pass at the requirement notes, the first spec draft, the code design, and version comparison.
I review and make the calls.

1. **Requirements.** After the interviews, AI organizes the notes and quickly flags details we missed. I turn that into an online document so users can confirm it once more.
2. **Spec.** Once the requirements are sorted, the first draft comes fast, with test scenarios already listed.
3. **Development.** I talk through the design with AI first, covering what to watch out for. Within a day I have code I can test, verify, and adjust.
4. **After delivery.** Changes usually come only from new requirements. Comparing two spec versions shows exactly what changed, so nothing slips between A and B anymore.
5. **Document formats.** I wrote my layout, style, and font choices into a Skill. PDF, PowerPoint, Word, Excel, images, interactive web pages, mind maps: whichever one is needed.

It felt like someone had finally wiped my dirty glasses clean.

## Who does "survival of the fittest" actually mean?

The ones who fit the current environment, not the strongest.

Darwin didn't coin "survival of the fittest."
Herbert Spencer did, in *Principles of Biology* (1864).
Darwin adopted it in the fifth edition of *On the Origin of Species* (1869) as another way to say "natural selection."

The line often quoted as Darwin's, that it's not the strongest who survive but the most adaptable to change, comes from management professor Leon C. Megginson in 1963, paraphrasing Darwin.

The idea still holds.
"Fittest" means best suited to the environment.
When the environment keeps changing, the fittest have to keep adjusting.
One adjustment isn't enough.

AI models keep improving at a remarkable pace.
The waves aren't stopping.

## From 3 weeks to 2–3 days: where does the rest of the time go?

Into the space between people.

The 2–3 days could be shorter.
Part of it is me being lazy.
The other part is that once I send a document, people need time to digest it.

The bottleneck used to be me: walking through the system, searching documentation, revising version after version.
Now the tools have caught up, and the bottleneck is how fast the other side can absorb what I send.

So what I'm adjusting now isn't how to write faster.
It's how to make what I write easier for others to understand quickly.

If you want to try this, start with one thing: after a requirement interview, hand the notes to AI and ask it to list the details nobody has pinned down yet.

## FAQ

**How much time does AI save on writing a functional spec?**
On my ABAP projects, going from requirement talks to a spec to testable code dropped from at least 3 weeks to 2–3 days.
That's my own experience with small and mid-sized custom requirements.
Sign-offs and test scheduling on large projects don't get shorter.

**Did Darwin say "survival of the fittest"?**
Not first.
Herbert Spencer coined it in *Principles of Biology* (1864), and Darwin adopted it in the fifth edition of *On the Origin of Species* (1869).

**Where should I start using AI for specs?**
Start with your requirement interview notes: have AI organize them and list what's still unclear, then confirm those points with users.

## References

- Darwin Correspondence Project, "Survival of the fittest": https://www.darwinproject.ac.uk/survival-of-the-fittest
- Darwin Correspondence Project, "Evolution misquotation": https://www.darwinproject.ac.uk/evolution-misquotation

## Related reading

- [[claude-skills-github-marketplace-en|Moving 32 Claude skills into a private GitHub repo]]
- [[remote-enabled-fm-authority-check|Does your remote-enabled Z function module check authorization? (Traditional Chinese)]]
