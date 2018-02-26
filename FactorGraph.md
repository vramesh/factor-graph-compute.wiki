## Methods

*** 

#### factor_graph.create

    factor_graph.create(input_data)

##### Description

Create new factor graph with 

##### Parameters

1. `input_data` - input

##### Returns 

`factor_graph_id(integer)` - a unique id for the factor graph the function just create

***

#### factor_graph.read

    factor_graph.read(fg_id)

##### Parameters

1. `factor_graph_id` - an unique id of a factor graph that has already been built

##### Returns 

`current_messages(dictionary)` - a dictionary that maps edges of the factor graph with `factor_graph_id` to their current messages

***

#### factor_graph.update

    factor_graph.update(factor_graph_id)

##### Parameters

1. `factor_graph_id` - an unique id of a factor graph that has already been built

##### Returns 

`dictionary` - a dictionary that maps edges of the factor graph with `factor_graph_id` to their current messages

***

#### factor_graph.delete

    factor_graph.delete(factor_graph_id)

##### Parameters

1. `factor_graph_id` - an unique id of a factor graph that has already been built

##### Returns 

`dictionary` - a dictionary that maps edges of the factor graph with `factor_graph_id` to their current messages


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
