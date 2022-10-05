### Hierarchical models


To explain what a non-hierarchical NN is, let's briefly summarize what defines a hierarchical NN.

Hierarchical models render neurons in the following order

```mermaid

graph LR;
    classDef activ stroke:#F6BE00, stroke-width: 2px;
    linkStyle 4 fill:#F6BE00;


    a1((a1)):::activ-->b1((b1));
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


<br>

### Non-hierarchical models

If we want to replicate the neural structure of the brain, we obviously can't limit ourselves to only sending signals one way, meaning that we can't rely on a predetermined hierarchical sequence for determining when which neurons get rendered.

//explain rendering method and calculation sequence here