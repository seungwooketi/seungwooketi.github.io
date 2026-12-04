---
layout: post
title: "Reading 'Determined': Could We Give AI Hormones?"
date: 2026-12-04 09:00:00+0900
description: Notebook thoughts from reading Robert Sapolsky's Determined. The book's picture of determinism and unpredictability looks oddly like today's AI models, which led to a small thought experiment about adding hormone-like factors to the step where a model selects its answer.
tags: reading-list llm UQ trustworthy-AI
thumbnail: assets/img/determined-thumb.jpg
og_image: /assets/img/determined-thumb.jpg
giscus_comments: true
related_posts: false
published: true
---

<p class="text-center"><small><em>한국어 버전: <a href="{{ '/blog/ko/determined-hormones-for-ai/' | relative_url }}">'Determined'를 읽다가: 인공지능에도 호르몬을 넣을 수 있을까</a></em></small></p>

{% include figure.liquid loading="eager" path="assets/img/determined-hero.jpg" class="img-fluid rounded z-depth-1" alt="A grid notebook page filled with handwritten Korean notes in blue ink, written while reading Determined" %}

In AI work, the question "why did the model answer that way?" comes up constantly. This post is about a book, though, not a paper. I have been reading Robert M. Sapolsky's [Determined: A Science of Life Without Free Will](https://www.penguinrandomhouse.com/books/592344/determined-by-robert-m-sapolsky/9780593153253), and these are the notes I scribbled along the way. It is a book about brains, and I kept thinking about models.

## Everything is determined?

Is everything determined, and is there no free will? The book takes the question seriously and argues its case through one line of evidence after another. Sapolsky's point is that human behavior is not chosen by a free will; it is the output that follows from the input. What we take in from outside is recorded somewhere through our senses, it becomes what we know, and everything we do afterwards is a response shaped by that record.

When two people decide differently in the same situation, the difference on this view is not their will. It is their response to everything they have learned from. In the extreme case, even someone who commits a crime did not freely choose it; a life had been recorded in such a way that this stimulus would produce that response.

Should we then stop holding people responsible for what they do, good or bad? I will leave that one to the philosophy class.

## Oddly like AI

What caught me is how much the determinism and unpredictability in the book resemble those of AI. The long effort to write down the principle of human decision in software led us to imitate the brain with artificial neurons, and now to very large models in which billions of connections interact, share what was recorded, and respond to stimuli.

Models like the Transformer produce text and images without ever having held a brush or a pen, and the way they respond feels uncertainly deterministic. Ask for "a picture of a dog" and it is settled that a dog will come back. Whether it is a Pomeranian or a Yorkshire terrier, a gentle dog or one that bites, depends on what the model has taken in and how that was recorded, and from outside that part stays uncertain. It connects to what I wrote about uncertainty in my [notes from UAI 2026]({{ '/blog/2026/uai-2026-uncertainty/' | relative_url }}).

It surprised me that Sapolsky's sentences about people still read naturally when you swap in a model. A model's answer does not come from its will either. It comes from the record of what it learned.

## The path a stimulus takes, and hormones

On how a stimulus travels through us, the book brings in a range of hormones and neurotransmitters. Some act on the cortex and support deliberate, rational judgment; others make an emotional response come more easily. The same person with the same record can give a different answer depending on the state of the body in that moment.

This is where current AI research overlapped for me. Some recent work locates the neurons in a network that respond to a particular kind of input and removes them; [TwinBreak](https://www.usenix.org/conference/usenixsecurity25/presentation/krauss), which I mentioned in my [CCS 2026 notes]({{ '/blog/2026/ccs-2026-notes/' | relative_url }}), is one example. Watching it feels a little like a film set in the late nineteenth century, when people probed brains with electrodes to see what would happen. It is also a reminder of how little we understand about the inside of these models.

## Could something go into the selection step?

If learned models are imitations of how the brain works and thinks, perhaps the analogy can be pushed one step further. Simplify today's models to the extreme and you get two stages: deriving candidates from what the model knows, and selecting an answer among them.

Could that selection step take in factors that influence decisions, the way serotonin, dopamine, norepinephrine and glucocorticoids do in us?

There is already a method of that kind. Temperature sets how boldly a model selects among its candidates. But it is a single number someone sets from outside, a long way from hormones that rise and fall with the situation. I am imagining a state, inside the model or beside it, that makes it more careful before a risky action and a little freer in small talk.

I am not sure this is a good idea. Hormones talk people into decisions they regret, too :) Still, separating what a model knows from the state it is in when it selects might be one more way of understanding and managing its uncertainty, especially for robots and agents, where acting carries weight.

I have not finished the book. The answer on free will stays with the philosophy class, and I will keep turning this thought over for a while.

## References

1. Robert M. Sapolsky, [Determined: A Science of Life Without Free Will](https://www.penguinrandomhouse.com/books/592344/determined-by-robert-m-sapolsky/9780593153253), Penguin Press, 2023
2. Krauß et al., [TwinBreak: Jailbreaking LLM Security Alignments based on Twin Prompts](https://www.usenix.org/conference/usenixsecurity25/presentation/krauss), USENIX Security 2025
