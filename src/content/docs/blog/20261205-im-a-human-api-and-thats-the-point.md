---
title: I'm a human API, and that's the point.
description: Programming has evolved over time, from low-level machine language to increasingly expressive, higher-level programming languages. A pattern emerges, software development relies on increasingly abstract tools, and the evolution of agents seems to follow the same trajectory.
---

5 December, 2026

<figure style="margin: 2rem 0; text-align: center;">
  <img src="/assets/im-a-human-api-and-thats-the-point/cover.jpg" alt="Cover images" style="max-width: 100%; height: auto; border-radius: 8px;" />
</figure>

Sometimes I feel like an interface, passing inputs and outputs between different models to reach a goal. I catch myself writing more questions and requirements than actual code. Still, I do it, because it feels fast, and often the result is right in one go. Maybe if I do it myself it is more effective, I have more control this way: only I know what I mean, while an AI agent may interpret me differently every time. 

Change is part of this field. Of course, this is a natural process. Take the introduction of compilers, a program that translates source code from a source language into a target language while preserving the program's functionality. It does this deterministically: you give it an input and it generates the same output consistently, and that output behaves just like the source. By contrast, Large language models probabilistically translate natural language, by infering meaning from incomplete descriptions, while a compiler preserves formally specified semantics. The thing is: natural language is ambigious.

That ambiguity is the core of this issue. Natural language sits higher in level of abstraction than any formal language, but it pays for that with vague words and sentences that allow multiple interpretations. A sentence cannot be mechanically proven right or wrong when it can be read in several ways. What LLMs show is that interpretation, while not exact, can be approximated. And that turns out to be good enough, for most things. So an LLM is not a compiler, but it plays a similar role. It raises the level of abstraction. And we have been here before.

Back in the early '70s, programmers still looked up assembly instructions to make their program work. They knew the machine intimately. And a higher languages like C took much of that over. And with it came a gradually transfer of control. We delegated certain decisions to the compiler, say for example to improve performance. It is easy to imagine that many engineers inspected the generated assembly and thought, "I could do that better." Yet in the early '70s, Dennis Ritchie's C let programmers describe in a human-readable form how a program should behave, and writing assembly became the compiler's job.

Every language has since then taken over more decisions while becoming more expressive, so that a few lines of code do far more. AI in software engineering look like the next step of that pattern, but there is a difference. Compilers made writing assembly largely unnecessary, whereas large language models seem to turn programming languages themselves into an intermediate step.

<figure style="margin: 2rem 0; text-align: center;">
  <img src="/assets/im-a-human-api-and-thats-the-point/illustration.png" alt="Cover images" style="max-width: 100%; height: auto; border-radius: 8px;" />
</figure>

If we follow that line, then the next step in this development is intent-based development. You give an explanation of what goal you want to achieve, and the system works towards the goal on its own. That's the driving force behind today's agents. And after that, perhaps we'll tell a system to improve a performance indicator by some percentage, and multiple agents will move towards it. But this is where the ambiguity returns. A metric does not tell the whole story about intent, and agents optimize what you measure, not what you mean.

The hard part of the future may not be in generating code, but stating clearly what we want.







 