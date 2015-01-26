# Requirements
* Python 2.7.X
* NumPy
* gnuplot

# Usage
## Running TSP solver - parallel_runner.py
Used to solve TSP with specified arguments
```
Usage: python aco_solver/runner/parallel_runner.py [options] number_of_ants iterations cities_file
```

**Options:**
  * -t - [population type](/skwarq/pyage-aco-solver/wiki/Problem-description#populations) (default 'cs') 
   * 'cs' - control sample population 
   * 'ch' - conflict handling condition population 
   * 'ac' - altercentric condition population 
   * 'ca' - classic ant population 
  * -a - pheromone influence factor (default 3.0)
  * -b - distance influence factor (default 2.0)
  * -r - pheromone evaporation coefficient  (0.01)
  * -q - pheromone deposit (default 1.0)
  * -p - allows user to specify how many times simulation should be run with the same parameters, script will run simulation as parallel process

### Input

Input file contains only cities coordinates in float format:

```
x0 y0
x1 y1
x2 y2
...
```

Which means that coordinates of city with id = 0 are (x0, y0) etc.

### Example inputs

* [TSPLIB examples](https://github.com/skwarq/pyage-aco-solver/tree/master/inputs/examples) downloaded from [TSPLIB website](http://www.iwr.uni-heidelberg.de/groups/comopt/software/TSPLIB95/) and converted to format supported by aco-solver. Best-known solutions are placed in file: **results**
* [Generated examples](https://github.com/skwarq/pyage-aco-solver/tree/master/inputs/generated) used for simple performance tests. Additional inputs can be generated with input_generator.py by specifying number of cities and map range.

## Generating average summary - avg_summary_generator.py
Generates average results with standard deviation from parallel_runner output files.
```
Usage: python aco_solver/summary/avg_summary_generator.py number_of_ants iterations dataset_name output_directory
```

## Generating summary - summary_generator.py