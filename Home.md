## Usage
To run simulation, use parallel_runner.py

```
Usage python aco_solver/runner/parallel_runner.py [options] number_of_ants iterations cities_file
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

## Examples
