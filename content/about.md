---
title: About
---

#### Contents
* [What Is This Website?](#what-is-this-website)
* [What Is RL?](#what-is-rl)
* [Why Is RL Interesting?](#why-is-rl-interesting)
* [How Does RL Work?](#how-does-rl-work)
* [Who Maintains This Website?](#who-maintains-this-website)

---

### What Is This Website?

This website compiles a list of research papers and resources to describe the evolution of RL algorithms over time. It’s a resource meant for novice researchers and hobbyists to learn more about breakthroughs in RL throughout the years.

---

### What Is RL?

RL is a machine learning paradigm that seeks to make optimal decisions by studying sequences of correlated events.

---

### Why Is RL Interesting?

In the late 20th century, AI researchers attempted to model different complex problems using  RL frameworks. After decades of research, the results stayed narrow. There were real successes (Tesauro’s TD-Gammon came close to the world’s best backgammon players with TD learning in the early 1990s), but they were hard to carry across to other problems, and RL spent years looking like a niche. True believers never lost hope. 

Ultimately, their persistence paid off. Fueled by new advances in [deep learning](https://en.wikipedia.org/wiki/Deep_learning), RL has finally taken off in the last few years. The paradigm has tackled many challenges that AI researchers had only recently declared to be decades out of reach.

In 2013, computer programs employing RL  were able to outperform humans in Atari games. In 2016, Alpha Go, a computer program, beat 18-time world champion Lee Sedol. Other programs went on to defeat professional players in many other games, including Poker, Dota, and Starcraft.

These achievements didn’t go unnoticed, with RL researchers soon having featured articles in top computer science conferences and the academia’s most prestigious journals, [Nature](https://www.nature.com/) and [Science](https://www.science.org/).

Games have provided the perfect test environment for different RL algorithms, although researchers have since refocused RL on more practical uses. See RL shines in solving complex problems that require planning a few steps ahead like robotics, exploration rovers, and of course, self-driving cars. Moreover, it’s used in bid optimization for online ad auctions and delivering individually tailored recommendations for your next song or movie.

RL has also become a key ingredient in training large language models, where reinforcement learning from human feedback is used to align them with human intent. More broadly, AI researchers believe that RL could one day bring us closer to [Artificial General Intelligence](https://en.wikipedia.org/wiki/Artificial_general_intelligence), i.e., the creation of intelligent agents capable of understanding or learning any intellectual task. In short, these computer programs would be capable of passing the well-known [Turing test](https://en.wikipedia.org/wiki/Turing_test).

---

### How Does RL Work?

Reinforcement Learning is a branch of machine learning that studies optimal decision-making to maximize a reward function (the equivalent of winning a game). Different algorithms attempt to maximize the reward differently, either by maximizing the value function, action-value function, policy, or a combination.

RL can either be model-based, with the algorithm attempting to figure out the transitions of the environment, or model-free, where the algorithm doesn’t care about learning the environment and focuses solely on maximizing a reward function or achieving a near-optimal policy.

Many RL problems are modeled as [Markov Decision Processes (MDPs)](https://en.wikipedia.org/wiki/Markov_decision_process), in which the agent sees the full state. When it only sees part of it, the usual case in practice, the model is a [partially observable MDP](https://en.wikipedia.org/wiki/Partially_observable_Markov_decision_process). It also leverages [dynamic programming](https://en.wikipedia.org/wiki/Dynamic_programming), [Monte Carlo simulations](https://en.wikipedia.org/wiki/Monte_Carlo_method), and of course, [neural networks](https://en.wikipedia.org/wiki/Artificial_neural_network).

In their seminal [reference](http://incompleteideas.net/book/the-book-2nd.html), [Richard Sutton](https://en.wikipedia.org/wiki/Richard_S._Sutton) and [Andrew Barto](https://en.wikipedia.org/wiki/Andrew_Barto) write: “Almost all reinforcement learning algorithms involve estimating value functions.”


---

### Who Maintains This Website?
[Shehab Yasser](https://www.shehabyasser.com)