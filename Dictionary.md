### Note

These are supposed to be simple summaries of the terms in question. If you want to know more than that, look it up yourself or ask someone else on the team. This isn't ideal but it's also redundant to add information here that's readily available on sites like wikipedia already.

## Cortex

Essentially the "blank slate" of the brain. Extremely diffuse at birth because there are almost no concepts from the outside world represented in it yet, gets less diffuse throughout lifespan as concepts become more concrete and inflexible.
Anything representing objective reality is encoded here whether it be memory, conscious knowledge, etc.
Monoamines/reward neurons essentially grow throughout the cortex and strengthen/recruit connections that the monoamine system responds to, meaning every concept encoded in the cortex exists because a reward system "decided" it was important.

## Monoamines

### Dopamine

Governs reward, approach, exploration, novelty. More detailed explanation [here](https://github.com/AB-GI/mono/wiki/Reward-systems#functions-of-the-dopamine-system)

### Serotonin

Governs status, which is essentially power over reality / the ability to overcome obstacless.
An obstacle is something that's in the way of a target that was prioritised by the approach system, meaning there's no serotonin system without first having functioning approach circuitry.

### Oxytocin (verify if it's actually a monoamine)

Governs maternal bonding, meaning bonding that isn't related to the fulfillment of tasks, but simply to another entity.(another human or animal in our case)
Also has significant physiological roles that are outside of the scope of this page.

### Vasopressin

Governs task based bonding, meaning if one entity (human) achieves a significant task with others, a vasopressin based bond is created between all those who contributed to the achievement.

## Action potential(AP)

When a neuron's activation level reaches a sufficient point, its electrical potential is "unloaded", meaning it creates an electrical signal, and also a physical wave of neural fluid that increases the activation level of surrounding neurons even if there's no synaptic connection.
Replicating the first part is as simple as using a binary activation function on our artificial neurons, the latter part however will be more performance intensive since it would require us to render every single surrounding neuron.

## Activation level

Biologically: the more ion gates on a neuron are open the higher its activation level since more open ion gates mean it's closer to reaching an AP.

Digitally: a neuron's activation level is a relatively simple response to its inputs. If its activation level exceeds 1 it fires an AP which will in turn increase the activation level of neurons it's connected to.

## Approach system

The idea is self-explanatory. This system is likely close to the brainstem or thalamus given how essential it is to voluntary movement, and is obviously governed by the dopamine system.

## Cerebellum

Has no obvious functions besides creating an abstract 3D representation of the outside world. This is likely a great candidate for testing the library due to its lack of connection to the rest of the brain.
