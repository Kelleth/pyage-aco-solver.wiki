Algorithm description

##  Ants
* **Classic Ant** - Classic ant used in ACO algorithm, consider both pheromone and distance while choosing path
* **Egocentric ant (ECAnt)** - The individuals who are "egocentric" would be more creative to try to find a new solution, finding their own way, less caring for others and for pheromone trail 
* **Alter Centric Ant (ACAnt)** - The individuals who are "altercentric" would follow the mass
* **Good Conflict Ant (GCAnt)** - These good at conflict handling will wait and observe the others
* **Bad Conflict Ant (BCAnt)** - Those bad at conflict handling will behave impulsively (in effect randomly)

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
