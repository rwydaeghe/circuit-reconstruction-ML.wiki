
 ## Idea 1

Problem can be split up in 2 separate problems

- finding the position and type of the components (classification)
- Finding the value associated with each component(regression)

This means that we can try to solve the problem by splitting it in two and training 2 models.

The first model uses as input circuits where the components are already placed and assigned a type (R,L,C,V) together with the output graph and tries to find the correct value for each component. This can be implemented using a regression method. To measure the error for this model we can use the squared error approach where we compare the correct graph with the graph the model produces in a couple of different points.

The second model tries to find the correct component type and node numbers given only the graph. This is the classification model. The error here can be a simple binary error where we just count the number of correct classifications.

After the models have been trained we can use these together to construct the circuit given only the output graph.

As seen in the input wiki page we use Netlist files to define our network. For the intermediate representation of our circuit (without values for the components) we can use the same Netlist file approach but with the value left out.

## disadvantages

- It is unclear to me as of now if the fact that we also have to predict the number of nodes in the network in addition to the circuits and circuit type will prove a difficult challenge. I can see that we may have to alter the error function to account for this or maybe even use a third network.

- Training 2 models comes with the obvious disadvantage that it will take more than 2 times the time that when we would train only a single model. If a solution can be found that only utilizes a single model then that will probably be preferred  over this approach for that reason.

# idea 2

it may be possible to transform the regression problem of assigning the values to the components to a classification problem. to do this we define a set of intervals and try to assign an interval to each of the components. This makes it so the problem becomes a [multi-label classification problem](https://machinelearningmastery.com/multi-label-classification-with-deep-learning/) as we need to assign multiple non-exclusive labels to each component.
)

## disadvantages
assigning intervals instead of specific values of course makes the output less precise. This could be solved by maybe trying to search for the best value for each component in the interval after the model produces the output by doing a  binary search on each component. This can however take a lot of extra time.