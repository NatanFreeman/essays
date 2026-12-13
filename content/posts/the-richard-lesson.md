+++
title = 'The Richard Lesson'
date = 2026-12-13T19:31:26Z
draft = false
+++

Is it just me, or is it kind of funny that Richard Sutton, of all people, is so confident that scaling up LLMs is a dead end?

When [Dwarkesh asks Sutton](https://www.dwarkesh.com/p/richard-sutton) what happens to all the information you pick up over the course of doing your job, Sutton explains that with an LLM it all has to go into the context window. “But in a continual learning setup, it just goes into the weights.”

Which weights?

Take this article. I’m having an LLM write it for me. I go through the first draft and tell it I wouldn’t have phrased something a certain way, I wouldn’t have segued like that, you’ve attributed a thought to me that I’ve literally never had, etc.

By the third draft it has a pretty good idea of how I write. That’s in-context learning. If I want it to remember what it learned for the next article, I can have it go through our conversation and write itself a skill. Every time I correct it, it can update the skill.

Now say I’ve written a thousand articles. At some point the LLM might decide that the easiest way to tell whether a paragraph sounds like me is to train a small neural network on my writing and run each paragraph by it before showing me the draft.

So now it’s in the weights. They just happen to be the weights of a neural network the LLM decided to create.

In fact, [recent papers](https://arxiv.org/abs/2611.21449) have shown that LLMs can already [hardcode small neural networks](https://arxiv.org/abs/2611.22055) in certain contexts. You can ask an LLM for a neural network that plays Breakout and it’ll literally give you the weights.

How far can you take this?

Say I give an LLM a GoPro video of somebody riding a bike and ask it to learn how to ride a bike.

You could feed a multimodal LLM a sequence of frames and have it specify the desired angle of each joint in a robot’s body. Presumably you’d want a much smaller network making those adjustments in real time. How do you train one off a single video?

Well, the LLM could build a simulation, train a controller in it and compare the result with the footage.

Say the cyclist stops pedaling on sharp turns and keeps the inside pedal up. The simulated cyclist keeps pedaling. You could probably ask an LLM today what it forgot to account for and it’d tell you the pedal would hit the ground.

What’s interesting is that it could have told you that before you showed it the video. It just didn’t occur to it when it was writing the simulation to give the pedals physical dimensions.

The smarter the LLM gets, the less accurate the simulation might have to be for it to close the gaps using what it already knows.

In fact, in this particular case why even bother fixing the simulation and retraining the neural network? Just hardcode the thing about the pedals.

How much of riding a bike could you get away with hardcoding?

When Tesla went from version 11 to version 12 of Full Self-Driving, [they replaced over 300,000 lines of C++](https://www.notateslaapp.com/software-updates/version/2024.32.20/release-notes/) in the city driving software with a single neural network trained on millions of video clips. Which sounds like a pretty good example of [*The Bitter Lesson*](https://bitterlesson.org/).

Except I suspect Astra 6.3 is already smart enough to write self-driving software that works pretty well. Give it access to the footage, a simulator and enough compute and you could probably get it to write two million lines of Rust. Maybe the car wouldn’t drive quite as smoothly as it would with Tesla’s latest models.

What I’m curious about is what happens when you give Astra another million videos of people driving.

Say it watches a few hundred instances of cyclists approaching sharp turns and figures out it can use the position of the pedals to help predict which way a cyclist is about to turn. It tests the idea against the rest of the footage and writes a few lines of Rust.

Did we hardcode that or did the model generalize from the data?

It used to be pretty easy to tell the difference because if you wanted to hardcode something you had to get a person to sit down and do it. Now you can scale up the amount of hardcoding you do by throwing more compute at it.

Of course, at some point Astra might look at the two million lines of Rust it’s written and decide it would be considerably easier to just train a neural network.

Which would mean we’d managed to automate the part where Tesla went from version 11 to version 12.

I think that’s the part of the argument about continual learning that I have trouble with. I can easily imagine Sutton being right about how much work it’s going to take to get from the architecture we have today to one that can continually learn.

I’m just curious how much of that work we’ll end up asking the architecture we have today to do.
