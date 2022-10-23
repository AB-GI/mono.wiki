# Autonomous reward systems

All neural networks that are currently being trained, no matter how impressive, still use imperative, or top-down reward systems, meaning connections are strengthened in response to "correct" outputs that are decided by a human, or another NN training it.

If you want to build a non-general AI that achieves a specific task, this is obviously the way to go, however it's quite unlike how certain biological rewards work.

There's obviously always some top down element. If you eat something tasty, your tongue sends a signal to the brain that immediately gets converted to a dopamine signal, which of course directly strengthens the connections that were active during the dopamine response. This essentially functions the same way as normal ML rewards do.

However, certain reward systems such as the dopamine and serotonin system, inherently respond to certain patterns in the [cortex](https://github.com/AB-GI/mono/wiki/Dictionary#cortex). Dopamine neurons inherently respond to cortical patterns that encode novelty/exploration/humor, while Serotonin neurons inherently respond to the cortical pattern that encodes the removal/overcoming of obstacles that were "blocking" the way to something the dopamine/approach system prioritised (essentially meaning power over reality).

This phenomenon is what enables humans to explore/approach something until they understand it "sufficiently", meaning there are other things that seem more worth approaching. If the dopamine system didn't inherently respond to novelty, it would result in the approach system being entirely governed by simple reward seeking behavior, that would only be reigned in by simple [danger detection](https://github.com/AB-GI/mono/wiki/danger&unknown-detection). (This happens to be how most animals work due to their relative lack of cortical capacity)

In summary, we will be attempting to recreate the reward systems that allow humans to have generalised intelligence. This is what sets us apart from other AI development projects.

<br></br>

# Functions of the Dopamine System

To clarify: The "dopamine system" is essentially referring to all dopamine neurons in the entire brain, since they're all interconnected, sort of like the roots or branches of a tree all connecting to the base of the tree, while still branching away from it.

### Approach (further research needed)

The dopamine system clearly governs the [approach system](https://github.com/AB-GI/mono/wiki/dictionary#approach-system). The main question here is whether is simply _is_ the approach system, or how exactly its prioritisation system is interpreted by other structures. For example it seems obvious that the [cerebellum](https://github.com/AB-GI/mono/wiki/dictionary#cerebellum) plays a key role in this (spatial representation + approach), however it's not at all clear how dopamine system outputs can be combined with 3D representation data from the cerebellum.
(further reseach needed)

### Reward

Dopamine activation is created by subsystems for inputs that are inherently rewarding. This is the case for every reward system and is analogous to standard ML training.

Food ->
tongue receptors ->
dopamine neurons ->
dopamine system activation ->
strengthening of activated neural connections

<br></br>

## Humor, Contrast, Novelty (further research needed)

One of our most significant challenges. The dopamine system respond to "novel" concepts and connections, without having any memory of their own since that's all in the cortex. This means that the only way for this to work even in theory, is that dopamine neurons preferentially connect to cortical neurons that exhibit some physical pattern.

## Working theories

### General diffusivity detection

[This study](https://www.sciencedirect.com/science/article/pii/S0197458017301616) (rough conclusion at the first 3 sentences of part 4. Discussion) may indicate the following:

Dopamine neuron density decreases throughout the ageing process, despite no reduction in dopamine synthesis potential, meaning that the pattern that dopamine neurons respond to might simply be diffusivity of signals, as it's well established that the neural structure of the cortex becomes less diffuse with age. (This requires no biochemical explanation, it's simply a function of the inherent self-stabilising properties of neural connections)

//add example images for more vs less diffuse neural structure

It would also make sense in the context of exploration, since a certain(high) level of signal diffusivity would cause the signal to be categorised as "unexplored territory".

Note that signal diffusivity would be strongly correlated with but not identical to structural diffusivity, as neural signals are based on immediate inputs, meaning any given situation the brain experiences can be more or less unfamiliar.

If this is correct, it's still a challenge to figure out how exactly general diffusivity of all cortical signals is aggregated.

### Physical proximity detection

Dopamine neurons connect cortical neurons that are both relatively physically close and relatively/completely unconnected. This would explain why humor is about bringing concepts together that are both at the same general level of abstraction while also being especially absurd, or in other words, especially incompatible in a "normal" sequence of thought.

Notes:

If the neurons are too unconnected/distant for a dopamine neuron to bridge the gap, does that result in classification as unknown/predator?

This seems impossible to solve until the [danger detection system](https://github.com/AB-GI/mono/wiki/danger&unknown-detection) is very well understood. It seems likely that it has something to do with general diffusivity of signals throughout the brain or potentially just the cortex, but it's far too early to tell.