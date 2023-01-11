## Learning Algorithm for Tree Automata

In this document, we present an algorithm that describes (1) how tree automata are learned from examples and (2) how a context-free grammar with shift/reduce conflicts is disambiguated based on the learned tree automata. 

We name the algorithm <span style="font-variant: small-caps">Discota</span> which stands for **Dis**ambiguating **Co**ntext-Free Grammar with **T**ree **A**utomata. 

We show that the <span style="font-variant: small-caps">Discota</span> algorithm is an optimization of Angluin's tree automata-learning framework by proving the equivalence of the tree automata learned from examples using <span style="font-variant: small-caps">Discota</span> and the tree automata learned from Angluin's framework.

### **Inputs: Example and Alphabet**

The examples are selected by the user and are in the form of tree-structured expressions.

Hierarchical structures -> properties that we can deduce from this


### **Verification through Angluin's Framework**


Given a conflict in CFG, 
use the Angluin algorithm to encode an example that removes the conflict, 
this part shows (or proves that) that the conflict is always gone.

<!-- 
    (me) But then, what happens when you provie an example that counters the previous example? 
         What will be the result of intersection?
-->






