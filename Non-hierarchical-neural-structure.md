### Hierarchical models


To explain what a non-hierarchical NN is, let's briefly summarize what defines a hierarchical NN.

Hierarchical models render neurons in the following order

```mermaid

graph LR;
    classDef activ stroke:#F6BE00, stroke-width: 2px;

    a1((a1))-->b1((b1));
    a2((a2))-->b1;
    a3((a3))-->b1;
    a1-->b2((b2));
    a2-->b2;
    a3-->b2;
    a1-->b3((b3));
    a2-->b3;
    a3-->b3;
    a1-->b4((b4));
    a2-->b4;
    a3-->b4;
    b1-->c1((c1));
    b2-->c1;
    b3-->c1;
    b4-->c1;
    b1-->c2((c2));
    b2-->c2;
    b3-->c2;
    b4-->c2;




```
Layer a -> layer b -> layer c -> etc.

This seperation of layers creates no issues, assuming that information only flows one way.

When a word is enclosed in quotation marks it means we're using non-standard terminology.

One "cycle" would be a full rendering of each layer in the NN, meaning going from input to output.

A neuron getting "rendered" means that its inputs and outputs are calculated.

One "step" would be a full rendering of one layer in the NN, meaning going from rendering the first input of a1 to the output of a3, or in other words, every neuron in a layer getting rendered.


<br></br>

### Non-hierarchical models

If we want to replicate the neural structure of the brain, we obviously can't limit ourselves to only sending signals one way, meaning that we can't rely on a predetermined hierarchical sequence for determining when which neurons get rendered.

//explain rendering method and calculation sequence here

This NN still looks like it's split into layers, but that's just to make naming and referencing easier in this example. 
Assume the same naming convention as in the first image. (a1, a2, a3, a4, b1, etc...)
<br></br>
Note that the connections are indicated by arrows. This is in order to show the direction in which the neural signal flows(obviously), which isn't necessary in a hierarchical NN graph.

![Step0 image](https://cdn.discordapp.com/attachments/957352710766723132/1028308776006193153/Step0.png)
<br></br>
All neurons obviously start out with an (activation level)[link to dictionary entry] of 0.

Now let's see what happens when we activate some input neurons.


What happens in this first Step is the following:
<br></br><br></br>
    Substep 1: Starting values of all neurons are calculated. Further details in following Steps. (This amounts to nothing in the current step as all neurons had the previous activation level of zero)
<br></br><br></br>
    Substep 2: New activation levels are calculated. The 2 input neurons a1 and a2 are fully activated (arbitrarily for simplicity). If you're unsure about why we're using binary neuron activation read (Digitising biological neurons)[link to chapter]
<br></br><br></br>
    Substep 3: Signals are calculated. In this case a1 and a2 are activated above 1, meaning they fire an action potential. An action potential always has the signal strength of 1 in this context, and all connections have been set to have a conductance(link to dictionary) of 0.7 for simplicity.
<br></br><br></br>

![Step1 Image](https://cdn.discordapp.com/attachments/957352710766723132/1028308817525624852/Step1.png)

(Other substeps, such as connections gradually weakening without use, connections being strengthened after use, and the effects of "global" neurotransmitters such as cortisol(link) won't be included in these examples)
<br></br><br></br>
Now for Step 2:
    (Unlabeled signal strength is always 0.7)
    Substep 1: Starting values of all neurons are calculated. a1 and a2 fired an AP(action potential), meaning their activation levels were reset to 0. (This is just the starting point. They're still activated by the end of this step because they're arbitrarily activated again, same as in the previous step.)
<br></br><br></br>
    Substep 2: Neuron activation levels are calculated. a1 and a2 are fully activated arbitrarily, b2 is fully activated because the total signal strength it received in the previous step is 1.4, which exceeds 1, while b2 is partially activated to 0.7 because that's the total signal strength it received. (Note that a neuron "being fully activated" and "firing an AP" mean the same thing in this context.)
<br></br><br></br>
    Substep 3: Signals are calculated. a1 and a2 do the same thing as in Step1, b1 sends a  signal of 0.7 to c2 (again, all connections have a conductance of 0.7)
<br></br>
<br></br>
![Step2 image](https://cdn.discordapp.com/attachments/957352710766723132/1028308889906729010/Step2.png)

Now for Step 3:
    Substep 1: Starting values of all neurons are calculated. Everything is set to 0 except b2, which remains at 0.7 because it didn't get activated. (Activation levels wouldn't persist completely between steps in the final build, but they do here for the sake of simplicity)
<br></br><br></br>
    Substep 2: Neuron activation levels are calculated.(This should start to be self-explanatory)
<br></br><br></br>
    Substep 3: Signals are calculated.
<br></br>

![Step3 image](https://cdn.discordapp.com/attachments/957352710766723132/1028308955178487888/Step4.png)

There are 2 more steps left in this illustration. Try to predict what they will look like, assuming that only a3 will be arbitrarily activated in each step.

Step4:<br></br>
![Step4 image](https://cdn.discordapp.com/attachments/957352710766723132/1028308955178487888/Step4.png)

Step5:<br></br>
![Step5 image](https://cdn.discordapp.com/attachments/957352710766723132/1028308991027183696/Step5.png)