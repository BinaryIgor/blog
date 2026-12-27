---
{
    "title": "AI & You: abdication vs amplification",
    "slug": "ai-and-you",
    "startedAt": "2026-12-28",
    "publishedAt": "2027-01-07",
    "excerpt": "We might laverage AI for sofware development in two major ways. They have completely different consequences on both our skills and psyche; also representing quite distinct philosophies of automation and responsibility. Let's explore the tradeoffs.",
    "researchLog": [ 2, 1, 0.5 ],
    "writingLog": [ 2, 2, 1.5 ],
    "tags": ["thoughts"]
}
---

## Two approaches

We might laverage AI for sofware development in two major ways:
1. **Abdication**
2. **Amplification**

They have completely different consequences on both our skills and psyche; also representing quite distinct philosophies of automation and responsibility. Let's explore the tradeoffs.

## Abdication

We cognitively offload ourselves and delegate thinking to AI. Instead of using it to extend our knowledge, capabilities and understanding, we replace our reasoning with LLMs.

How does it look in practice? We could ask AI to implement a whole feature for us - not giving it any specific boundaries, assumptions, constraints or technology/approach it should use. In the worst case, we can do this for the whole module, application or even a system:

> I need an API to manage users. Generate me something that might be consumed by this UI.

Or:

> Integrate my system with this API.

Or:

> Users should be able to message each other and receive notifications.

It is certainly possible to get *some results* in this way, but **the less we specify and the more decisions and the details are left out to AI, the higher is our abdication degree**. What does it mean? 

We are no longer in the driver's seat; there is little or no understanding of what & how our system is doing and why. What are its various characteristics:

* Availability
* Reliability
* Performance
* Lifecycle
* Constraints
* Tradeoffs
* ...

\
Asking AI to generate solutions from such a high-level prompts make it producing code at the pace & volume impossible to review. We will either need to trust that it works as we wished or figure out new (probabilistic) ways of ensuring it does what was specified (asking AI to generate tests for its code is not a good guarantee). In many cases, especially at the begining of the project/system, we might initially get pretty far and look extremely productive from the outside. After all, we are churning out features like there is no tomorrow! But, the more we settle in this way of doing things, the more we loose touch with our system. It has a rather grim consequences:
* **Feature bloat** - aren't they more of a liability than an asset? Do users even utilize them? Without a strict specification/detailed prompts and more incremental changes, we most likely will get features from AI we did not ask for - it has to make lots of assumptions. And, with the inhuman speed of *the vibe approach*, there will no no time for reflection and analysis  
* **We do not know how our system works** - understanding/debugging means either asking AI for a fix and/or digging into the details of a fundamentally unknown system and figuring out what might have gone wrong; in the former case, we cannot even validate - being ignorant of our system's details - whether the fix was permanent or temporary and/or specific to this particular problem instance
* **Responsibility** - how to take ownership of a generated black box? I do not see how it is possible - control and responsibility can be taken only for the things we know, are able to explain and change
* **Skills and judgement deterioration** - offloading important decisions and reasoning to AI means that we no longer exercise these fundamental capabilities; needless to say, *what is not used gets lost*. By following this strategy, we are voluntarily deskilling ourselves. It could be taken up to a point of no longer being able to say whether AI propositions are good or bad  - judgement comes from making decision and seeing their results in the real world; if we stop doing it, it will only get worse

\
As we see, **Abdication maximizes output here and now, but the costs are substantial - we lose our independent engineering capability**, the very crucial factor that makes us able to design, understand, build and modify complex systems in the first place. *Who are we, once it is lost?*

Is it then possible to laverage AI to increase our productivity, while retaining - and ideally increasing - our independent technical competence? Can we use it not only to increase output in the current moment, but also to optimize for the constant capability growth?

## Amplification

Yes! We might use AI to constantly amplify all our skills, knowledge, understanding, experience and abilities - instead of replacing them. It can also help us tremendously with learning - if we remain disciplined about it. Here, reasoning is always on us; so is understanding and responsibility - we simply laverage AI as a tool to do things that otherwise would take us much more time and energy; or sometimes could just be impossible due to time constraints (TODO: example). 

Some examples: 
* **Extremely powerful search engine and information synthesis** - especially for sparse/poorly-organized/unclear/scattered all over the place documentation or searching through multiple information sources to get *a simple yes/no or how to answer*; still, we should ask for sources and occassionaly check them, depending on the answer importance/verifiability
* **Personalized teacher** - it can explain most topics fairly well and what is the most important - in a contextual, specific to our needs way. Contextualization could be the most distinctive feature here - we might not just ask: *How does SQL joins work?*, but: *I have these two tables (giving their schemas); explain to me what happens underneath the hood, with examples, when they are joined.* But, there is a danger of gaining superficial knowledge in this way - mistaking reading plausible explanations with understanding; we must remain active throughout the process to prevent it
* **Critic & reviewer** - given a full context about the system, we could ask it to criticize our architecture, propose improvements and/or alternative ways of achieving our means. Event if we do not end up using its exact suggestions, they will broaden our perspective on what we are trying to accomplish
* **Codebase exploration** - we can laverage it to signficantly speed up exploring and understanding any codebase - asking questions about conventions, architecture, features of the systems, issues, etc. Given the source code, we could of course eventually get to these answers on our own, but LLMs can speed up this process dramatically (TODO: extend or leave it shortened)
* **Data generation** - given schema of the needed data, LLMs are great at generating lots of it (or even better, scripts to do it!); we can then utilize this data for various tests - of the implemented code and especially performance: *how does our app behave under more realistic load and/or data volume?*
* **Documentation synchronization** - good at keeping it up to date but mixed when it comes to creating it...
* **Planning & scoping changes** - once we have designed a feature, process or module - [do not offload this part to AI](#abdication) - it might be helpful in scoping and planning changes in more detail so that they are reviewable and deployable in manageable steps. As with many other activities discussed here, we could also come up with the plan ourselves first and then ask AI to review it, so that it can be improved, changed or just validated - using the machine to extend, elevate and amplify our independent thinking abilities
* **Well-defined and bounded code generation** - delegating incremental implementation clearly specified features and/or making constrained, focused changes in the codebase with already established style and conventions (by humans). LLMs are also great at generating scripts to automate various operations - Bash/Python/JavaScript files that might take us a few hours to write, might be generated in seconds and since their scope is limited, they are easy to review and verify


Then, instead of asking:
> I need an API to manage users. Generate me something that might be consumed by this UI.

We take a much more incremental and controlled approach:
> In the UserController.java file, you can find a definition of user-management API - there are operations and types, but no implementation yet.
> Let's: 


Notice a pattern here: **we are always in command, knowing exactly what is implemented and why**. We play the primary role, AI is secondary - helping us with exploration, finding patterns and information, as well as automating more tedious part of a development process - generating repeatable code from specific prompts, aligned with already established codebase conventions.

## Contextuality

One might object that we do not need to understand all we...

## Agency

Human-led automation vs black boxing.

## Would you rather...

What would you rather?


<div id="post-extras">
<hr class="post-delimiter">

### Notes and resources

* Counter point to not knowing your system characteristics: AI will have it embedded
* Models will just get better bro (fundamental information problem)
* Is research the same as the search engine use-case?
* Already established style and conventions challenge/explanation
* https://larsfaye.com/articles/the-question-is-the-work
* https://larsfaye.com/articles/agentic-coding-is-a-trap
* https://blog.remote-mcp.com/p/the-grug-brained-ai-developer-an-e3a
* when (what?) generate code vs delegate it to AI

</div>