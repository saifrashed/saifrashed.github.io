---
title: I'm a human API, and that's the point.
description: Programming has evolved over time, from low-level machine language to increasingly expressive, higher-level programming languages. A pattern emerges, software development relies on increasingly abstract tools, and the evolution of agents seems to follow the same trajectory.
---

5 December, 2026

<figure style="margin: 2rem 0; text-align: center;">
  <img src="/assets/im-a-human-api-and-thats-the-point/cover.jpg" alt="Cover images" style="max-width: 100%; height: auto; border-radius: 8px;" />
</figure>

Sometimes I feel like an interface, passing inputs and outputs between models to get the job done. More often than not I spend my time formulating requirements opposed to writing code. Still, I do it, because it feels fast, and occasionally the model correctly infers an one-hit output. That must've been a show of ingenious prompting, and just like an addict in a chase to his next high I strike my keyboard in a search for the next one-hit wonder, but in vain, the devil is in the details, and during these moments I catch myself spending the majority of my time steering the model by writing corrective prompts, and wandering off to a recurring thought: Maybe I should do it myself, why would I delegate it to a model, instead of regaining control, is that not more important than speed?

Change is inherently part of this field, because the problems we try to solve change, and the tools we use to solve them change as much. Take the introduction of compilers, a program that translates code from a source to a target language while preserving the program's functionality. It does this deterministically: you give it an input and it generates the same output, consistently. By contrast, Large language models probabilistically translate natural language, by infering meaning from incomplete descriptions, while a compiler preserves formally specified semantics. The thing is: natural language is ambigious.

That ambiguity is the core of this issue. Natural language sits higher in level of abstraction than any formal language, but it pays for that with vague words and sentences that allow multiple interpretations. A sentence cannot be mechanically proven right or wrong when it can be read in several ways. What these models show is that interpretation, while not exact, can be approximated. And that turns out to be good enough, for most things. So an LLM is not a compiler, but it plays a similar role. It raises the level of abstraction. And we have been here before.

In the early '70s, programmers studied assembly instructions to write their programs, and this made them know the machine intimately. The introduction of human readable code in higher languages like C made the exact details less relevant. And with it came a gradually transfer of control. We delegated low level decisions to the compiler, say for example to improve performance. It is easy to imagine that many engineers inspected the generated assembly and thought, "I could do that better." Yet in the early '70s, Dennis Ritchie's C let programmers describe in a human-readable form how a program should behave, and writing assembly became the compiler's job.

Every language has since then taken over more decisions while becoming more expressive, so that a few lines of code do far more. The use of AI in software engineering looks like the next step of that pattern, but there is a difference. Compilers made writing assembly largely unnecessary, whereas large language models seem to turn programming languages themselves into an intermediate step.

<figure style="margin: 2rem 0; text-align: center;">
  <img src="/assets/im-a-human-api-and-thats-the-point/illustration.png" alt="Cover images" style="max-width: 100%; height: auto; border-radius: 8px;" />
</figure>



But this is where the ambiguity returns. A metric does not tell the whole story about intent, and agents optimize what you measure, not what you mean.

The hard part of the future may not be in generating code, but stating clearly what we want.







 