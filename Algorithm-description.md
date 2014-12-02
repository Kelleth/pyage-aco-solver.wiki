Algorithm description

##  Ants
#### Classic Ant
Consider both pheromone and distance while choosing path <br />
Path attractiveness `(pheromone ^ pheromone influence) * (1 / distance ^ distance_influence)` <br />
Default factors used by ant:
* pheromone influence = 2.0
* distance influence = 3.0

#### Egocentric ant (ECAnt)
The individuals who are "egocentric" would be more creative to try to find a new solution, finding their own way, less caring for others and for pheromone trail <br />
Path attractiveness `(1 / distance) ^ distance_influence` <br />
Default factors used by ant:
* distance influence = 3.0

#### Alter Centric Ant (ACAnt)
The individuals who are "altercentric" would follow the mass <br />
Path attractiveness `pheromone ^ pheromone_influence` <br />
Default factors used by ant:
* pheromone influence = 2.0

#### Good Conflict Ant (GCAnt)
These good at conflict handling will wait and observe the others <br />
Path attractiveness `(14 * egocentric_pheromone + 2 * altercentric_pheromone + 2.5 * good_conflict_pheromone + 0.5 * bad_conflict_pheromone / 4) ^ pheromone_influence` <br />
Default factors used by ant:
* pheromone influence = 2.0

#### Bad Conflict Ant (BCAnt)
Those bad at conflict handling will behave impulsively (in effect randomly) <br />
They just choose path randomly irrespective of pheromone and distance

## Populations
* **Classic Ant Population** - contains only classic ant
* **Control Sample Population**
 * 22% egocentric
 * 15% altercentric
 * 45% good conflict
 * 18% bad conflict
* **Guilt Condition Population**
 * 3% egocentric
 * 46% altercentric
 * 23% good conflict
 * 28% bad conflict 
* **Anger Condition Population**
 * 6% egocentric
 * 6% altercentric
 * 63% good conflict
 * 25% bad conflict 