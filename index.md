---
layout: default
title: "Vibecoding: A new way of creating software. Is it viable?"
subtitle: "A one-sentence hook that tells a general reader why this research matters."
author: "Merleth Munoz"
banner: "/assets/img/vibecoding.jpeg"
banner_alt: "Illustration of a windsurfer riding a wave beside a code editor, with the words Vibe Coding"
paper:
  citation: "Fawzy, A., Tahir, A., & Blincoe, K. (2026). Vibe coding in practice: Motivations, challenges, and a future outlook – A grey literature review. In *Proceedings of the IEEE/ACM 48th International Conference on Software Engineering: Software Engineering in Practice (ICSE-SEIP ’26)* (pp. 212–223). Association for Computing Machinery."
  link: "https://doi.org/10.1145/3786583.3786866"
---

How many ideas have succumbed due to a lack of abilities in order to create said idea? How many people have given up in trying to innovate due to a lack of resources, time, or knowledge? What if that was no longer a limitation?

In the last couple years, we have seen the evolution and the boom of artificial intelligence. Specifically, in [generative AI](). Now, people can create texts, emails, images, etc., with just a prompt, and a model can create something new based on that. Because of that, people can now do and create things that before seemed impossible for them. Among these new creations is an interesting concept: using generative AI to create software. 

Using AI to aid in software creation is not new in the field of software development. However, in recent years people have started using generative AI to generate code for them. Initially, it was used to auto complete lines of code. Then, writing sections of code, and now, used to code right alongside a software developer. However, a new practice started to emerge in the last two years: “what if I tell AI what I want and it codes everything for me”. This opens a new world of possibilities and enables people to create applications by just using natural language and without having any knowledge in developing software.

In February 2, 2025, almost two years ago, Andrej Karpathy coined this new way of developing as “vibe-coding”. 

<div class="tweet">
<blockquote class="twitter-tweet" data-dnt="true"><p lang="en" dir="ltr">There&#39;s a new kind of coding I call &quot;vibe coding&quot;, where you fully give in to the vibes, embrace exponentials, and forget that the code even exists. It&#39;s possible because the LLMs (e.g. Cursor Composer w Sonnet) are getting too good. Also I just talk to Composer with SuperWhisper…</p>&mdash; Andrej Karpathy (@karpathy) <a href="https://x.com/karpathy/status/1886192184808149383?ref_src=twsrc%5Etfw">February 2, 2025</a></blockquote>
<script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>
</div>

{% include video.html youtube="5OWurmg41tI" title="What is Vibe Coding? by Matt Palmer" caption="Matt Palmer, *What is Vibe Coding?* (2025)" %}

In comparison of normal software development or AI-assisted, vibecoding doesn’t prioritize how the code works under the hood, but more about how the final product works and how it looks like. 
As a Computer Science at Brigham Young University that is intrigued about how AI is changing the software industry, I was curious about this new practice. Which people are choosing to “vibe-code”? Why are they choosing to do it? And is this a viable approach in how we create software in the future? I will share about the findings of a research based on this practice and the commentary of Senior Software Engineer Ronald Munoz.

## Why people start 

There are several reasons why people might choose to vibe code. Research presented at the [International Conference on Software Engineering](https://doi.org/10.1145/3786583.3786866) investigated through different venues as to what are the main motivations why people engage in this practice. 

### Speed and Efficiency

Speed and efficiency was —by a large margin– the main reason why people decided to vibe code. This makes sense, as vibecoding leaves the writing of code entirely to the LLM, which is way faster than manualy writing the code, specially when it is someone that has minimal or no experience in coding. Partitioners in this study discussed that work that would otherwise take them weeks would now take them just a few hours. This increase of efficiency and speed was not only noted by beginners, but also by experienced developers and organizers. This reason is confirmed in my interview with Munoz since when asked about why people choose to vibecode, he answerd that people decide to do it because it is easy. 

### Accessibility & Empowerment

The second leading motivation reported for vibecoding is how it lowers barriers for non-coders to create their own software. Instead of having to learn a programming language, the basics of programming, and the necessary tools and knowledge in order to create what one person might want, this person can instead describe what they have in mind in their own natural langugae and get a result in return. 

### Learning & Experimentation

The third leading motivation as to why people decide to vibe code is to learn and experiment. These venues mentioned using vibecoding as a hands-on tutor and as a sandbox for trying out new ideas, and these practitioners described that by experimenting with prompts and outputs, they quicky developed an intuition about what works and what doesn't. This also enabled coders to explore new programming languages and frameworks in an accelerated pace without any type of formal training and it also helped them to speed up learning and confidence in coding tasks.

### Other motivations. 

Other reported motivations for vibe coding were: Creative Exploration, Fast Prototyping, Reducing Mental Effort, Frustration Avoidance, Escape Complexity, Curiosity or Play. While the article did not go in-depth over these motivations, they were still reported and are interesting to see. 

## The rush

Moving unto the actual experience of vibecoding, a vast mayority of practitioners (64% of the pracitioners that reported their experience while vibe-coding) reported a positive experience while vibe coding. They described it as fast and easy. Often, they even described it as "magical". The people of this group said that they could get working aplications within minutes by having simple, natural conversations with the AI. The way AI created imidiate results created a sense of momentum that the practitioners described as addictive. Some, even described this feeling like a dopamine hit when the final result that the person wanted, such as a prototype, deployments, or related events came quickly together. 

## The cracks

Now, 64% of people had an amazing experience with AI. That leaves 36% that did not experienced the same thing. 13% of that total experienced promt struggle and iteration. What does this mean? This means that the first result that they got was not quite what they wanted, so they prompt the AI to fix the problem. The AI would change some things, but it wasn't exaclty what the user wanted, so the user sent another prompt, and they continued this cycle until they got the result that they wanted. Some of these individuals even reported that they went through hundreds of iterations before the code was usable. The next biggest group of those that had a negative experience was of 11%, and they reported something called Code Breakdown or Abandoment. This happens when the generated code was so complex and buggy that some practitioners reported to scrapping or abanding projects all together. 

When practitioners were asked about the quality of the code, the vast mayority agreed that the quality of the code was flawed, error-proned, fragile, etc. Only 3% of the venues that mentioned the quality of the code mentioned the code being clean and high quality. This now puts into question about how do people that vibecode check the quality of the code generated. When asked about what he thought about the quality of vibecoded software, Munoz answered similarly to the mayority, although more pessimistic, as he called it "bad-quality" code and that vibecoding has no future in the software developer industry, but it is fine if someone that has no previous experience with coding makes a program while vibecoding. 

## Who checks?

This reasearch also explored the quality assurance (QA) practices of vibe-coders. Quality assurance, as the name suggests, is the practice of evaluating the quality of the code to assure that the final user has a cood product. This includes verifying if the code is fast enough, if it is secure enough, is it doing what it is supposed to do. The results were interesting. Most practitioners that mentioned any practice of quality assurance (or lack there of) reported that they skipped this step of QA, just trusted what the AI gave them, reprompted the AI instead of debugging or straight up delegated QA back to the AI. Only 29% of those who reported how they ensured the quality of the code menitoned any type of manual testing or edits. With some of them emphizing the risks of using this generated code in production without any type of review, with the vast mayority of these individuals being experienced developers that already have experience in writing code that is used at larger scales.

If anything, vibecoding in a production environment might impact others. In the interview I brought up the question of what was Munoz's experiene with developers that vibecode. His response was rather negative. He said that it was evident who were the individuals that vibecoded, as the architecture of their code was inferior and they did not understood their own code. As a result, this caused more problems to the other members of the team.

He, however gave an interesting answer when asked about what would be a responsible use of vibecoding. He said that in order to do this practice responsibly, the person has to do deterministic checks of the code to ensure that the code is doing what it is supposed to be doing it the correct way, without relying on the impredictive nature of an LLM's generative funtionalilty. 

## Moving Foward

Vibecoding is here to stay, that is clear. Whether that is a good or a bad thing deppends on who exactly is doing it. It is good that it opens the ability to new people to create programs useful for them instead of doing repetitive and tedious tasks. This leaves people the choice and the ability to spend time in more important and valuable assigmsnets. However, if it is by an actual developer it can be dangreous. If they do not check the quality of the code, it can cause issues such as security breaches, lower performances, incorrect behaviour, and all of those things in a business setting can create critial issues, the most important ones being a loss of revenue or getting into actual legal problems. 


---

<div class="references" markdown="1">

## References

Fawzy, A., Tahir, A., & Blincoe, K. (2026). Vibe coding in practice: Motivations, challenges, and a future outlook – A grey literature review. In *Proceedings of the IEEE/ACM 48th International Conference on Software Engineering: Software Engineering in Practice (ICSE-SEIP ’26)* (pp. 212–223). Association for Computing Machinery. [https://doi.org/10.1145/3786583.3786866](https://doi.org/10.1145/3786583.3786866)

Palmer, M. [@mattpalmer]. (2025, March 27). *What is vibe coding?* [Video]. YouTube. [https://www.youtube.com/watch?v=5OWurmg41tI](https://www.youtube.com/watch?v=5OWurmg41tI)

</div>
