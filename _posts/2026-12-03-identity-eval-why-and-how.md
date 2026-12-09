---
layout: post
title: "Finding Engineers' GitHub Accounts: An Eval"
date: 2026-12-03
---

As an engineer, I want to stay up to date with what other engineers are doing. One great way to do this is to find an interesting startup and lookup their engineer's github accounts.

This can be great for finding useful and novel opensource projects, as well as what engineers are publically contributing code to and inferring why.

For a particular startup, going through the effort of searching for these github accounts and looking through them for anything of interest can take several hours. Being comprehensive, fast, and most importantly accurate with this work is what this project is after.

In the end I made something that allows me to effectively look through the opensource footprint of hundreds of engineers in a single work day and use agents to satisfy my curiosity.

It is worth mentioning (perhaps better elaborated in a seperate post), that taking this data and distiguishing between personal interests and company interests is quite difficult. Moving a step beyond this toward predictive power is another order of difficulty. 

For example, personal interests are usually seen as starring a coding agent repo or forking an interview cheat sheet. You can assume company level interest if more than one engineer at a company interacts with the same niche repo within a short period of time. There is also a taxonomy to interest signals, stars have the least valence, PR's and issues the most.

Ultimately I learned that this source of data is fundamentally too ambiguous to really make something with which actions can operate off of. Though it is great for personal education.

The very first problem I encountered and a prerequisite to whatever I could possible want to build in the future, was *accuracy*. An identity resolution problem. When googling someones basic employee information to find a related github account, are they the same person? How do you know?

I went through a variety of naive approaches for how to systematize this: 

___

The first was a "match-as-you-go" pipeline. For each employee, I'd search for GitHub candidates, enrich them, and have an LLM act as detective to reason about and score the lineup. If the best candidate cleared a 70% confidence threshold, it was slapped with a match label and written to the database.

<!-- ![alt text](../assets/images/first-naive.png) -->

However, this ran into problems:
1. Each employee was resolved in total isolation, the LLM had no memory of what it had alread matched, and if an employee was better suited for a later or earlier github candidate it could not propose that match because it could not see it.
2. Because the candidate pool is mostly noise, if there is 1 candidate that mentions the company, usually in the profile field with an @company, the LLM will immediately choose that option regardless of weather it makes any sense given the personal signals of that candidate (different name, etc). This is a classic example of anchoring bias.

The second naive approach was to show the LLM everything at once. The entire roster and all candidates in a single prompt. This solved the isolation problem. The LLM could now reason about exclusion, catch conflicts, and propose matches as a group rather than one at a time.

<!-- ![alt text](../assets/images/second-naive.png) -->

The first glaring problem with this is that it *didn't scale*, the prompt size was quadratic; **employees x candidates**. You can make the employee and candidate list smaller by categorizing for technical roles and only searching for this subset, as well as running cheap high confidence matching methods first (for example sometimes employees will just immediately state their github), it was still intractable for larger mid sized companies and above.


...

What started as a pursuit that leveraged LLM's semantic abilities to solve the entity resolution problem all on its own (a tale as old as 2023; slapping an LLM on a problem to solve it), turned into a mature deterministic pipeline with an LLM minimally involved only when it matters most.

