## Methods

*** 

#### factor_graph.create

    factor_graph.create(input_data)

##### Parameters

1. `input_data` - input

##### Returns 

`fg_id` - a unique id for the factor graph the function just create




## Methods
* create(input_data)
    * converts 2d array into factor graph
    * **input_data** is a 2d array
    * returns **fg_id**, an int that is the factor graph id 
* read(fg_id)
    * prints out current values of nodes and edges for factor graph with given id **fg_id**
* update(fg_id)
    * update parameters for factor graph with given id **fg_id**
* delete(fg_id)
    * deletes factor graph with given id **fg_id**
* run(fg_id, terminating_condition)
    * runs factor graph with given id **fg_id**
    * **terminating_condition**, a condition to check during run for factor graph to know when to stop running (e.g. convergence)
