---
layout: default
title: "When Is the Present?"
date: 2026-12-07
summary: 
---

## When Is the Present?

---

#### Re- Present -ation.

*"World is my representation." - Schopenhauer (1818)*

Studying at the intersection of neuroscience, AI, and control theory, I have come across this word many times in different contexts. Yet I have never found a definition that people mutually agrees on and that I find satisfying. Before we start talking about today’s topic -- *Are we living in the present?* -- I want to talk briefly about the how I view meaning of **representation**.

The World is always given to us as a "present", and we re-present it.

We do not have direct access to **the world as it is in itself (what Kant called the _Ding an sich_)**. The world is also constantly changing, and we can access it only through noisy multisensory information, within the forms of _time_ and _space_. 

This is somewhat philosophical, but in **AI**, a representation is commonly understood as a latent vector or a set of features that encodes raw data (like images, text, or video), so that a model can process or learn from it. By finding a compressed or interpretable form of representation, we may better understand how a model works, reuse what it has learned for other tasks, or even align and mechanistically control its behavior for our needs.

In **systems neuroscience**, I think there are two ways of looking at how neuronal activity (such as spikes) interacts with the world remains an open question. Are the spikes we observe the “byproducts” of the generative process of the underlying neural population dynamics? Or do they “encode” and “represent” properties and hidden variables of the external world? There is evidence for both views, and I believe in both.

More mathematically, if we write the firing rate as $r(t)$, do we describe it as:

$r(t)=f(param_1,param_2,param_3,\ldots)$ or as $r(t)=g(h(t)),\ \dot h(t)=f(h(t),u(t))$

where $h(t)$ is the population state and $u(t)$ is an input from another brain region? In the first expression, the parameters might describe behavior, such as arm velocity, or a property of the visual world, such as the orientation edge detector. The first equation asks which features a neuron is tuned to (params). The second asks how a population’s activity evolves to produce the firing rate we observe.

Lastly, in **control theory**, as in a state-space representation, the meaning of _representation_ is closely tied to the dynamical-systems perspective. If we think of a biological agent as a dynamical system pursuing “self-preservation” in this consistently changing world, **one question is how it estimates the conditions it needs to regulate to maintain homeostasis.** To estimate the present state $x(t)$ from noisy observations $y(t)$; a problem we call *state estimation* - we can use past information about how the system and the world change. We can predict the current state from the previous estimate, $\hat{x}\_{t \mid t-1} = f(\hat{x}\_{t-1 \mid t-1})$ and this $f$ is what we call a dynamical model. When the new observation $y_t$ arrives, we can use it to update that prediction.

> I found it very beautiful that to *accurately perceive the present* (optimal state estimation) is in exact **duality** with identifying the most faithful dynamical system *striving to predict the future* (system identification).

Well, I have many thoughts on the question **_Does a good representation necessarily lead to a good model of the dynamics, and vice versa?_** But I’ll save those for the next post in this series. These questions resonate with Yann LeCun’s work on JEPA and with a question that also comes up in examples like word2vec: what information does a model have to preserve to predict what is missing or what comes next? In neuroscience, how can we infer the dynamics underlying cognition and movement and build more faithful neural foundation models and control complex neural activities that go beyond representing behavioral variables?



<p align="center">
  <img src="{{ '/assets/writings/representation.png' | relative_url }}" width="600">
  <br>
  <em>Figure 1. The present of the world and its representation. The black apple marks an event in the world at time $t$. The orange apple marks when a representation of that event becomes available, at $t+\delta$. $\delta$ represents a sensory processing delay.</em>
</p>




## The Flash-Lag Illusion

### Why might we need to model the future to act in the present?

YOU ARE NOT ACTUALLY LIVING IN THE PRESENT. What do you mean? I’m right here, enjoying this coffee.

Eye, ear, or hand… all kinds of sensory systems have an inherent delay of roughly 30–80 ms, depending on the sensory pathway, because it takes time for signals to travel through the body to the brain. So the information that our brain represents is already from the past! If we are only observing the world and doing nothing, this won’t matter that much. However, unfortunately or fortunately, we do need to act on the world. If we want to achieve the desired outcome at an exact moment in the real world, and if what happens during that delay determines how successful the outcome is, then the brain must model what will happen next.

Think about catching a moving ball. If your representation contains only the ball’s current position, how do you decide how far to move your arm, or how fast? But if your representation also contains information about the ball’s motion, such as its velocity or acceleration, you can estimate where it will be when your hand reaches it. If we assume that its velocity is constant over a short interval, then: $p_{t+\Delta}\approx p_t+v_t\Delta$

So what I want to say here is that a *current representation can contain information about past motion that helps us predict the future.*

Let’s look at an interesting experiment involving the **flash-lag illusion *(Figure 2)*.**

<p align="center">
  <img src="{{ '/assets/writings/Flash_lag.gif' | relative_url }}" width="600">
  <br>
  <em>Figure 2. The flash-lag illusion.</em>
</p>


There are two stimuli, one red and one green. The red stimulus moves along a continuous trajectory. At time $t$, the green stimulus flashes just below it. Yet the red stimulus appears slightly ahead of the green one.

You may ask, what is so special about the red stimulus appearing ahead of the green one? Surprisingly, **at the exact moment of the flash, the two are at the same horizontal position!** 

Even after several decades of debate, there is still no consensus on the underlying mechanism. I want to introduce two potential explanations for this phenomenon.

### Hypothesis 1: The Brain is extrapolates from the past

The information from the past that we can use here is the trajectory of the red stimulus. The brain may use that trajectory to **extrapolate** the position of the red stimulus slightly forward, compensating for the time it takes to process visual input. The green stimulus, by contrast, has no past trajectory to extrapolate, so it appears to lag behind. Romi Nijhawan proposed this motion-extrapolation account in the 1994 paper [Motion Extrapolation in Catching](https://pubmed.ncbi.nlm.nih.gov/8035873/).

This may explain how a computation that helps the brain predict a moving object’s position can also produce a visual illusion. Such a visual system would compensate for delays by extrapolating the positions of moving objects forward in time. But then comes the next question: what if we flash the green stimulus at the exact moment the red one stops? Would the lag still appear?

So, if the position we see depends entirely on extrapolating the preceding trajectory, we might expect the red stimulus to **still overshoot** its stopping point. In fact, when the red stimulus stops at the flash, the apparent offset can largely disappear *(Figure 3)*. What I find interesting is that the red stimulus has followed the same trajectory right up to the flash. What happens **after** that moment can make a difference to where we perceive it to have been **at that moment**.


<p align="center">
  <img src="{{ '/assets/writings/Flash_lag_stop.gif' | relative_url }}" width="600">
  <br>
  <em>Figure 3. What happens if the red square stops?</em>
</p>



### Hypothesis 2: The brain uses later information to correct an earlier state

[Eagleman and Sejnowski (2000)](https://pubmed.ncbi.nlm.nih.gov/10720334/) proposed an alternative account, which they called **postdiction.** Their proposal was that the position we attribute to the moving object at the moment of the flash can depend on motion information arriving within roughly 80 ms _after the flash begins_. 

How come this possible?

In their account, the green flash marks the moment whose position is being estimated. If the red square keeps moving, the positions it occupies immediately afterward can pull that estimate forward. If it stops, its later positions stay at the stopping point. The surprising part is which moment the estimate belongs to. The visual system has had a little more time to collect evidence, yet the position we perceive is attributed to the moment of the flash. 

What we experience as the present may be a representation that the brain generates.
### Awareness might not be available during reflex

Awareness (by which I mean being in the present moment) seems to take time. To perceive the current state, the brain has to gather noisy evidence, estimate the state from that evidence, and sometimes even make a prediction. Reflexes may be too fast for this. When we touch hot water, a spinal circuit can start pulling our hand away before we become consciously aware of what happened. We may only notice the movement once it has begun, and it may feel as if we chose to move. This may be why we can be aware of our hand pulling away without being aware of what set the movement in motion.
## What about other perception?

In the visual flash-lag experiment, we saw how motion just after a flash can shape what we see as having happened _at that moment_. What about our other senses? What about hearing? 

I’ve always been amazed by how musicians in an orchestra can be in sync together, especially when a soloist and the orchestra have to come in together during a concerto. Think about what that takes.

1. Each musician has to anticipate when the beat will fall and start moving in time to meet it. 
2. They’re doing this in a noisy environment, surrounded by other instruments. 
3. The instruments themselves aren’t perfectly synchronized. Imagine a violin coming in 25 ms after the piano and a cello coming in 6 ms after it. Yet I might hear (perceive) all three as landing on the _same beat_. 

In music perception, the moment when we hear a sound as landing on the beat is called its _perceptual center_, or _P-center_. How quickly the sound builds up, how long it lasts, and what it sounds like can all affect where we hear that moment. [Danielsen and colleagues (2022)](https://link.springer.com/article/10.3758/s13414-021-02393-z) explored this by asking musicians to synchronize with different sounds. A later study asked a question even closer to the orchestra example: if you shift the onsets of several instruments slightly apart, where do listeners hear the beat of the combined sound?

Things get even more interesting when we can *see* the musician. In study by [Vatakis and Spence (2006)](https://pubmed.ncbi.nlm.nih.gov/16213656/), listeners watching piano clips were equally likely to say “I saw it first” or “I heard it first” when the video led the audio slightly. For guitar clips, the sound generally had to come first for the responses to split evenly. Same eyes, same ears, yet the timing judgment shifted depending on the action people saw and the sound it produced. The timing offset where the two answers are equally likely is called the _point of subjective simultaneity_. We can also measure the _range_ of delays over which the sight and sound still feel simultaneous.

What I find interesting is that to hear something as _offbeat_, you already need a sense of where the beat is. If you were to count along: *one, two, three, four*, that sense of the beat you’re carrying is part of what I meant by current brain state, $z_t$.

Now your friend claps. That clap is the new sensory input, $y_{t+1}$. If it lands just as you count _three_, you hear it as right on the beat. If the very same clap lands halfway between _three_ and _four_, you hear it as offbeat. This shows the state-dependent perception as follows: $z_{t+1}=f(z_t,y_{t+1})$

What I hear “right now” depends partly on what I was already keeping track of just before the sound arrived. In that sense, maybe we can think of the perceived present as a kind of state estimation under noise. The clap gives me new evidence, and the beat I’ve been following gives me a way to interpret it.

Can something that feels simultaneous to me fall at a slightly different moment for you? Some people pick up tiny differences in pitch. Some notice fine visual details, while others are especially sensitive to somatosensory. I wonder how much of that variation we can explain by differences in neural conduction speed, and how much depends on what each person has learned to notice.

## Can We Engineer the Perceived Present?

If the same pair of events can feel simultaneous to one person and slightly off to another, could we deliberately engineer what feels _in sync_?

Here is one thought experiment I have in mind pretty simple. I’d present two stimuli at slightly different times and ask people, on each trial, “In sync or out of sync?” I’d vary the delay and repeat each one several times while recording neural activity. Then I’d ask two questions. **First**, at the same physical delay, what differs in a person’s neural activity between trials they call “in sync” and trials they call “out of sync”? **Second**, if I look only at trials that person called “in sync,” can I still tell from their neural activity how far apart the stimuli actually were?

That second question is the one I keep coming back to. When someone says “in sync,” how much information about the delay is still **available**, and where in the brain can we read it out? If we could recover the physical delay even on trials that felt simultaneous, that would suggest something I find surprising. *The brain may preserve a difference in timing even when we experience the two signals as belonging to the same moment.*

I.e., can we engineer the time?

Today we have discussed about the present and representation.

Next time, I’ll revisit the fundamental duality of dynamics and representation, which I believe is important for building faithful brain-computer interface algorithms.