## Usage
aco-solver should be compatible with Python 2.7.X

```
Usage: python aco_solver/runner/parallel_runner.py [options] number_of_ants iterations cities_file
```

Options:
  * t - colony type (default 'cs')
   * 'cs' - control sample colony
   * 'gc' - guilt condition colony
   * 'ac' - anger condition colony
   * 'ca' - classic ant colony
  * a - pheromone influence factor (default 3.0)
  * b - distance influence factor (default 2.0)
  * r - pheromone evaporation coefficient  (0.01)
  * q - pheromone deposit (default 1.0)
  * p - allows user to specify how many times simulation should be run with the same parameters, script will run simulation as parallel process, only best solution will be printed

## Input

Input file contains only cities coordinates in cartesian system:

```
x0 y0
x1 y1
x2 y2
...
```

Which means that city with id 0 coordinated are (x0, y0) etc.

## Examples
