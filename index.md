---
layout: default
title: "Vibe Coding: A new way of creating software. Is it viable?"
subtitle: "A one-sentence hook that tells a general reader why this research matters."
author: "Merleth Munoz"
banner: "/assets/img/vibecoding.jpeg"
banner_alt: "Illustration of a windsurfer riding a wave beside a code editor, with the words Vibe Coding"
paper:
  citation: "Fawzy, A., Tahir, A., & Blincoe, K. (2026). Vibe coding in practice: Motivations, challenges, and a future outlook – A grey literature review. In *Proceedings of the IEEE/ACM 48th International Conference on Software Engineering: Software Engineering in Practice (ICSE-SEIP ’26)* (pp. 212–223). Association for Computing Machinery."
  link: "https://doi.org/10.1145/3786583.3786866"
---

How many ideas have been abandoned because the person behind them lacked the skills to build them? How many people have given up on innovating due to a lack of resources, time, or knowledge? What if that was no longer a limitation?

In the last couple of years, we have seen the evolution and boom of artificial intelligence, specifically [generative AI](https://www.ibm.com/think/topics/generative-ai). Now, people can create texts, emails, images, and more with just a prompt, and a model can create something new based on it. Because of that, people can now do and create things that before seemed impossible for them. Among these new creations is an interesting concept: using generative AI to create software.

Using AI to aid in software creation is not new in the field of software development. However, in recent years people have started using generative AI to generate code for them. Initially, it was used to [autocomplete lines of code](https://codegen.com/glossary/ai-code-completion/). Then, it was used to write sections of code, and now, it is used to code right alongside a software developer. However, a new practice has started to emerge in the last two years: “What if I tell AI what I want and it codes everything for me?” This opens a new world of possibilities and enables people to create applications using just natural language, without any knowledge of software development.

On February 2, 2025, almost two years ago, [Andrej Karpathy](https://en.wikipedia.org/wiki/Andrej_Karpathy) gave this new way of developing a name: “vibe coding.”

<div class="tweet">
<blockquote class="twitter-tweet" data-dnt="true"><p lang="en" dir="ltr">There&#39;s a new kind of coding I call &quot;vibe coding&quot;, where you fully give in to the vibes, embrace exponentials, and forget that the code even exists. It&#39;s possible because the LLMs (e.g. Cursor Composer w Sonnet) are getting too good. Also I just talk to Composer with SuperWhisper…</p>&mdash; Andrej Karpathy (@karpathy) <a href="https://x.com/karpathy/status/1886192184808149383?ref_src=twsrc%5Etfw">February 2, 2025</a></blockquote>
<script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>
</div>

{% include video.html youtube="5OWurmg41tI" title="What is Vibe Coding? by Matt Palmer" caption="Matt Palmer, *What is Vibe Coding?* (2025)" %}

Compared to traditional or [AI-assisted software development](https://www.sonarsource.com/resources/library/ai-assisted-software-development/), vibe coding doesn’t prioritize how the code works under the hood, but rather how the final product works and what it looks like.

As a Computer Science student at Brigham Young University who is intrigued by how AI is changing the software industry, I was curious about this new practice. Who is choosing to vibe code? Why are they choosing to do it? And is this a viable approach to how we create software in the future? To find out, I turned to [a study on this practice](https://doi.org/10.1145/3786583.3786866) by researchers Ahmed Fawzy and Amjed Tahir of Massey University and Kelly Blincoe of the University of Auckland, both in New Zealand. Their work was presented this year at the International Conference on Software Engineering. Because vibe coding is so new, the researchers didn't run a lab experiment. Instead, they reviewed 101 blog posts, videos, articles, and forum threads where people described their own experiences with vibe coding, and they pulled out 518 firsthand accounts of why people vibe code, what it was like, and how they checked their work. I also interviewed my older brother, Ronald Munoz, a senior software engineer, to get the perspective of someone who works with code every day.

## The promise 

By far, the most common reason people gave for vibe coding was speed. Practitioners described finishing work that would otherwise take weeks in just a few hours. This was consistent in all groups: experienced developers, organizations, and individuals all reported this exact same boost. When I asked Ronald why people vibe code, his answer was simple: "It's easy."

The second reason is access. Normally, if someone wants to build software, they have to learn the basic principles of programming, a [programming language](https://en.wikipedia.org/wiki/Programming_language), and a whole set of tools. When someone vibe codes, they skip all of that. They just describe what they want in plain language and get a result back. 

The third reason, and it didn't surprise me because I have done the same, is learning. Many people use vibe coding as a hands-on tutor or a [sandbox](https://en.wikipedia.org/wiki/Sandbox_(software_development)). By trying out different prompts and seeing the results, many practitioners reported an intuition on how the code works. Some even reported using it to pick up new programming languages without formal training. I am an example of that. See this website? It was vibe coded, and because of that I learned a new, simple way to build a blog website. 

Additionally, people also mentioned [prototyping](https://sparkbusinessworks.com/blog/prototyping-in-software-development/) ideas quickly, avoiding frustration, and simply having fun. 

## The rush

Moving on to the actual experience of vibe coding, 64% of the people who shared their experience called it positive. They said it was fast and easy. Often, they even described it as "magical." The people in this group said that they could get working applications within minutes by having simple, natural conversations with the AI. The way AI created immediate results built a sense of momentum that practitioners described as addictive. Some even compared this feeling to a dopamine hit when the result they wanted came together quickly. Another 8% described the experience as fun and said it gave them a sense of creative satisfaction.

## The cracks

The other side of the story shows another perspective. About 13% described getting stuck in a loop: The results were close, but not right. They then asked AI to fix it. It did, but not exactly the way the person wanted. So they tried again, and again, and again. Some of these individuals reported trying hundreds of times before getting a result they were satisfied with. Another 11% had an even worse story. The code ended up so big, tangled, and buggy that they abandoned the project altogether, while 2% reported that the experience was confusing or that there were many misunderstandings, and 2% found that the AI [made things up along the way](https://cloud.google.com/discover/what-are-ai-hallucinations).

This raises a question: who is checking the code?

In software, [quality assurance (QA)](https://www.iso.org/quality-management/quality-assurance) means testing code to make sure it's fast, secure, and does what it's supposed to do. The study found that most vibe coders skip this crucial step. They trust the AI's output, ask the AI to fix its own mistakes, or even ask the AI to do the testing. Only 29% of practitioners mentioned any manual edits or testing where they took charge and actively were seeking to ensure the quality of the code. These practitioners tended to be experienced developers who knew how crucial this step is and the cost of not doing it. 

Ronald has seen the consequences firsthand. He mentioned that "...it is evident [who vibe codes]". He described that their code was poorly organized, and when asked what the code was doing, they couldn't explain what it did, so the rest of the team had to fix and clean up that code. His final verdict was that vibe-coded software was of "bad quality and had poor [software architecture](https://www.computer.org/resources/software-architecture)."

## Moving Forward

Is vibe coding viable? The answer is, well, it depends. 

For those who don't know how to code, it is a genuine breakthrough. They can now create a small app that automates a tedious task, prototype an idea, or even create a personal tool that frees up time for more valuable work. Even Ronald, who is rather skeptical of using vibe-coded software in a formal [production environment](https://www.suse.com/topics/definition/production-environment/), agrees that this use is fine. 

For professional software, though, the risks are real. Code that nobody understands or tests can cause critical risks such as [security breaches](https://www.ibm.com/think/topics/data-breach), poor performance, and incorrect behavior. In a business, that can mean loss of revenue or even legal trouble. Ronald's idea of responsible vibe coding comes down to this: AI is unpredictable by nature, so whatever checks its code shouldn't be. Ensure it is [deterministic](https://en.wikipedia.org/wiki/Deterministic_algorithm), so no matter how many times you pass the same information, the result will always be the same. 

If you want to try it, go ahead! However, follow this advice: 

- Start small; that way you get experience of how this process works. Don't go too big or do anything that handles sensitive information.
- Test what you get. Don't assume that the result is correct.
- Know when to call a human. If people depend on your code, it means it is a good time to ask someone who knows how to code to look at it. 

---

<div class="references" markdown="1">

## References

Fawzy, A., Tahir, A., & Blincoe, K. (2026). Vibe coding in practice: Motivations, challenges, and a future outlook – A grey literature review. In *Proceedings of the IEEE/ACM 48th International Conference on Software Engineering: Software Engineering in Practice (ICSE-SEIP ’26)* (pp. 212–223). Association for Computing Machinery. [https://doi.org/10.1145/3786583.3786866](https://doi.org/10.1145/3786583.3786866)

Palmer, M. [@mattpalmer]. (2025, March 27). *What is vibe coding?* [Video]. YouTube. [https://www.youtube.com/watch?v=5OWurmg41tI](https://www.youtube.com/watch?v=5OWurmg41tI)

</div>
