## layout: post

title: "Finding Engineers' GitHub Accounts: An Eval"
date: 2026-12-03

As an engineer, one of the best ways to stay sharp is to look at what other engineers are building. Pick an interesting startup, find their engineers' public github accounts, and you can see what open source they are contributing to and infer the problems they are trying to solve.

Doing this by hand for one company takes hours. I wanted to do it systematically. In the end I made something that allows me to look through the opensource footprint of hundreds of engineers in a single work day and use agents to satisfy my curiousity.

The very first problem I encountered and a prerequisite to whatever I could possible want to build in the future, was *accuracy*. An identity resolution problem. When googling someones basic employee information to find a related github account, are they the same person? How do you know?

I went through several approaches to systematize this: 

---

The first was a "match-as-you-go" pipeline. For each employee, I'd search for GitHub candidates, enrich them, and have an LLM act as a detective to reason about and score the lineup. If the best candidate cleared a 70% confidence threshold, it was slapped with a match label and written to the database.

![alt text](../assets/images/first-naive.png)

However, this ran into problems:

1. Each employee was resolved in total isolation, the LLM had no memory of what it had alread matched, and if an employee was better suited for a later github candidate it could not propose that match because it could not see it.
2. Because the candidate pool is mostly noise, if there is 1 candidate that mentions the company, usually in the profile field with an @company, the LLM will immediately choose that option regardless of weather it makes any sense given the personal signals of that candidate (different name, etc). This is a classic example of anchoring bias.

The second approach was to show the LLM everything at once. The entire roster and all candidates in a single prompt. This solved the isolation problem. The LLM could now reason about exclusion, catch conflicts, and propose matches as a group rather than one at a time.

![alt text](../assets/images/second-naive.png)

The first glaring problem was scale. As the employees list and candidate pool grew, the number of possible pairings blew up. Filtering for technical roles and resolving obvious cases first helped, but it was still intractable for larger companies.

---

Around this time I started researching OSINT techniques. I joined practitioner communities, pulled years of conversation history, and had an LLM surface techniques relevant to GitHub account discovery. I evaluated each one and built the useful ones into the pipeline as additional discovery methods. Some of these could resolve an account directly rather than scoring a list of candidates.

This changed the shape of the pipeline. The direct methods ran first and commited their matches. The LLM only handled whoever was left.

![alt text](../assets/images/naive-pipeline.png)

This cut the LLM's workload significantly. But I had reduced the workload by trusting the earlier methods to get their matches right.

One of the discovery methods guessed email addresses, a common technique used in sales. If an employee's name was Big Bogs, and they worked at Witewally, try [big@witewally.ai](mailto:big@witewally.ai), [bogs@witewally.ai](mailto:bogs@witewally.ai), and so on. Sometimes github can tell you which account an email belongs to. When it hit, you got a concrete account instead of a confidence score.

This worked. The project was suddenly producing usable results. But looking through and finding errors, it was clear I had only verified half of the relationship for these new results. GitHub told me which account owned that email. It didn't tell me I'd guessed the right email for the right employee. An employee named Sally Salmon gets the guessed address [sally@witewally.ai](mailto:sally@witewally.ai), the lookup resolves to some account, and now the system is confident it found Sally. But sally@ could belong to a completely different Sally at the company. The lookup succeeded, so the whole chain looked solid.

![alt text](../assets/images/naive-match-line.png)

When in reality this chain was broken up into two parts of attestation, person to email, and email to github account. Each segment needing its own justification and having its own level of certainty.

![alt text](../assets/images/attestation-chain.png)

This attestation chain which I started calling a "lead", now allowed for all leads to be stacked up and reviewed together at the end. This solved the recurring pattern of methods working and commiting in isolation. Now discovery methods are solely concerned with *just* discovery and generating leads. Thus called "generators". 

Every lead that comes in, the respective candidate account is enriched. Profile data, activity, names, whatever is available. This will be the evidence that is used to corroborate or contradict a github accounts relationship to a person.

The last stage called the "arbiter". It looks through the leads and asesses them using decision logic to bind identities and ship to the database.

![alt text](../assets/images/generator-arbiter-pipeline.png)

The promising innovation here is in the arbiter stage. It's where the make-or-break decisions happen.

What is it that the arbiter sees? What the arbiter sees are essentially two views. The first is the leads themselves. Which generators found which candidates, and whether any employees are competing for the same account.

![alt text](../assets/images/arbiter-decisions-diagram.png)

The second is the evidence. Every candidate that arrived through a lead got enriched. Profile name, bio, etc. The arbiter compares what it knows about the person against what the account says about itself. From what is visible, what matches up? Does anything differ?

![alt text](../assets/images/arbiter-evidence-diagram.png)

Alice's evidence lines up to a T, same name and location. This is the best possible case, Alice would win when competing with a conflicting roster member. Dave is also a clear cut case of rejection.

But what happens when some evidence corroborates and some contradicts? The first name is the same but the location is different. What if the github account is so empty you have very little to go off of?

This is where the decision logic breaks down, and where an LLM steps in.

The LLM sees only the cases that fall through. A profile name that's close but not exact. A bio that might reference the company in a different language. If the case is just ambiguous and the account only has a correct company field in the bio, but there are semantic connections the hard logic can't grasp.

Now I had a pipeline that could fully explain itself, every edge case could theoretically be addressed. The potential for achieving both precision *and* recall was there, and it was quite exciting. 

But to get to that point I wasn't about to spend countless hours looking at data and piecing together decision logic by hand. I needed to automate.

But at this point the errors were building up beyond what I could manage by hand, 

...

What started as a pursuit that leveraged LLM's semantic abilities to solve the entity resolution problem all on its own (a tale as old as 2023; slapping an LLM on a problem to solve it), turned into a mature deterministic pipeline with an LLM minimally involved only when it matters most.