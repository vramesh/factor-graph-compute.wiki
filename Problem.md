## Methods

#### problem.solve

    problem.solve(path_to_input_file, config_path="default_config.json")

##### Description

A wrapper function around the entire factor graph computation. Users simply run problem.solve() without worrying about the behind-the-scenes computations, and the answer is returned.

##### Parameters

1. `string` - `path_to_file` - specifies a path to data
2. `string` - `config_path` - (optional) a path to JSON file specifying configuration for problem, sets to a default_config.json file if not specified

##### Returns 

`JSON Object` - `answer_dictionary` - python dictionary containing answers to problem e.g. {x_1: ~, ..., x_n: ~}

