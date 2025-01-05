* inputs ( X )
   
   values you want to track

   feature sets: each feature set contains a number of features ( from a single reading/status )

   caution: you can never change the inputs directly,
            because they are or real (input) data or outputs values from a previous hidden layer.

* outputs ( y )

   targets or classifications

   values that will be calculated by the neural network

   classes: possible values to classify feature sets

* neuron

   values of the elements/points of the hidden layers

* weights: are used to influence the result of the (next) calculation (magnitude)

* bias: are used to influence the result of the (next) calculation (offset)

* batches

    calculate in parallel. 

    helps in generalisation. 

* batch size: max 32 otherwise overfitting

* forward function

    is used to calculate the neuron values in the next layer
    
* activation point / function 

   output = ReLu ( input * weight + bias )

   The output of an activation function for a neuron becomes the input for the next neuron ( in the next layer )

   **IMPORTANT!** 

   Most commonly, the output layer is going to have a different activation function than those from the hidden layers

   In some case, the activation function can be mixed per layer ( different activation function for neurons in a layer )

* activations functions (types)

    * step function ( output is either 0 or 1 )

        * if the input is greater than 0, then output = 1

        * otherwise output is 0

    * sigmoid ( better than step function, because it allows more values between 0 and 1, more granularity, smoother )

        * better able than step function to define how close result was to 0 or 1

        * if the input is greater than 1, then output = 1

        * if the input is greater between 0 and 1, then output = 1 / ( 1 + e(-x) )

        * otherwise output is 0

        * issue with this function: vanishing gradient problem

    * ReLU (rectified linear unit)

        * if the input is greater than 0, then output = input

        * otherwise output is 0

        * fast ( because not complex )

    * softmax

         * a bit more advanced than the ReLU

         * more specific to the output ( last ) layer

* loss 

    calculation for how wrong is the neural network

* optimizer

   changes weights and biases to set them to the optimal value

   in order to decrease the loss

   this is where the magic happens and where the human mind cannot follow anymore...

   Daniel optimizer

* back propagation

* learning rate

   how much of previous knowledge do we want to keep vs new knowledge

* epoch

   iteration

* scaling data

    normalize values,

    changing data to values between -1 and 1,

    meaning of the values stays the same

* dead network

   a network with a lot of nodes set to 0

   possible solution to a dying network: initialize the biases to a non-zero value


