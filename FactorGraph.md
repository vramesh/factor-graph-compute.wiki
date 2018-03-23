## Methods

#### factor_graph.initialize_nodes_and_edges

    factor_graph.initialize_nodes_and_edges()

##### Description

Populates nodes and edges within the factor graph

##### Parameters

Method takes no parameters.

##### Returns 

Method does not return.

***


#### factor_graph.create

    factor_graph.create(input_data)

##### Description

Create new factor graph with states, initial messages and update functions specified in `input_data`

##### Parameters

1. `dictionary` - `input_data` - input TBD

##### Returns 

`integer` - a unique id for the factor graph the function just create

***

#### factor_graph.read

    factor_graph.read(factor_graph_id)

##### Description

Read the current messages from all edges of the factor graph with id `factor_graph_id`

##### Parameters

1. `int` - `factor_graph_id` - an unique id of a factor graph that has already been built

##### Returns 

`dictionary` - a dictionary that maps edges of the factor graph with `factor_graph_id` to their current messages

***

#### factor_graph.update

    factor_graph.update(factor_graph_id)

##### Description

TBD

##### Parameters

1. `int` - `factor_graph_id` - an unique id of a factor graph that has already been built

##### Returns 

TBD

***

#### factor_graph.delete

    factor_graph.delete(factor_graph_id)

##### Description

Delete the factor graph with id `factor_graph_id`

##### Parameters

1. `int` - `factor_graph_id` - an unique id of a factor graph that has already been built

##### Returns 

`boolean` - a boolean value indicating `true` if a factor graph with `factor_graph_id` exists

***

#### factor_graph.run

    factor_graph.run(factor_graph_id, terminating_condition)

##### Description

Run the factor graph with id `factor_graph_id`and stop the process when `terminating_condition` are met

##### Parameters

1. `int` - `factor_graph_id` - an unique id of a factor graph that has already been built
2. `TBD` - `terminating_condition` TBD (could either choose function format or string format (choice of \"number_iteration\", \"convergence_threshold\", etc.)) (a condition to check during run for factor graph to know when to stop running)

##### Returns 

TBD
