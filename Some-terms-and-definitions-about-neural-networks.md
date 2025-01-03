inputs

   values you want to track, caution: you can never change the inputs directly,
            because they are or real (input) data or outputs values from a previous hidden layer

   features from a single status

neuron ( values of the elements/points of the hidden layers )

weights = are used to influence the result of the (next) calculation (magnitude)

bias = are used to influence the result of the (next) calculation (offset)

batches
    calculate in parallel
    helps in generalisation

batch size = max 32 otherwise overfitting

forward function
    to calculate the neuron values in the next layer
    
activation point / function 
    output = ReLu ( input * weight + bias )

activations functions

    ReLU = rectified linear unit 
    Step function
    sigmoid
    softmax

loss

optimizer
   changes weights and biases to set them to the optimal value

back propagation

learning rate
   how much of previous knowledge do we want to keep vs new knowledge

epoch = iteration

scaling data = normalize values,
    changing data to values between -1 and 1,
    meaning of the values stays the same

important to keep values small across the neural network,
    otherwise risk to explode values deep in the hidden layers

initializing weights and biases
    weights between -1 and 1
    biases set to 0

dead network
   a network with a lot of nodes set to 0


