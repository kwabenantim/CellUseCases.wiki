# Overview
## Types of cell-based simulations
On/off-lattice

Cell-centre / cell polygons


# Example
## Creating Cells
A Cell object contains information about a cell including the type of cell, the cell's mutation state, its cell-cycle model, and other properties of the cell.
### Creating Individual Cells
Make objects for some cell properties
```c++
#include "SmartPointers.hpp"
#include "WildTypeCellMutationState.hpp"
#include "StemCellProliferativeType.hpp"

MAKE_PTR(WildTypeCellMutationState, p_mutation_state);
MAKE_PTR(TransitCellProliferativeType, p_proliferative_type);
```

Create a cell-cycle model
```c++
#include "UniformCellCycleModel.hpp"

UniformCellCycleModel* p_cell_cycle_model = new UniformCellCycleModel;
```

Create a single cell, set some properties, and initialise
```c++
#include "Cell.hpp"

CellPtr p_cell(new Cell(p_mutation_state, p_cell_cycle_model));
p_cell->SetCellProliferativeType(p_proliferative_type);
p_cell->InitialiseCellCycleModel();

std::vector<CellPtr> cells;
cells.push_back(p_cell);
```

### Generating Cell Collections
Generate a collection of cells
```c++
#include "CellsGenerator.hpp"

std::vector<CellPtr> cells;
CellsGenerator<UniformCellCycleModel, 2> cells_generator;
cells_generator.GenerateBasicRandom(cells, 16, p_proliferative_type);
```

## Creating Meshes
Meshes hold information about the spatial representation of cells.

Generate a 4x4 mesh
```c++
#include "HoneycombMeshGenerator.hpp"
#include "MutableMesh.hpp"

HoneycombMeshGenerator mesh_generator(4, 4);
MutableMesh<4,4>* p_mesh = mesh_generator.GetMesh();
```

## Creating Cell Populations
Create a 2D cell population object to connect mesh with cells. This connects each cell to its spatial representation.
```c++
#include "NodeBasedCellPopulation.hpp"

NodeBasedCellPopulation<2> cell_population(mesh, cells);
```

### Output Writers
Add output writers to the cell population
```c++
#include "CellIdWriter.hpp"
#include "CellLabelWriter.hpp"
#include "CellVolumesWriter.hpp"

cell_population.AddCellWriter<CellIdWriter>();
cell_population.AddCellWriter<CellLabelWriter>();
cell_population.AddCellWriter<CellVolumesWriter>();
```

## Creating Simulations
Create an off-lattice simulation
```c++
#include "OffLatticeSimulation.hpp"

OffLatticeSimulation<2> simulator(cell_population);
```

### Simulation Options
Set some simulation options
```c++
simulator.SetOutputDirectory("SimulationOutputDirectory");
simulator.SetEndTime(24.0); // 48 hours
simulator.SetDt(1.0 / 60.0); // 1 min
simulator.SetSamplingTimestepMultiple(1); // 1 min
```

### Boundary Conditions
Define a simulation boundary
```c++
#include "SphereGeometryBoundaryCondition.hpp"

c_vector<double,2> centre = zero_vector<double>(2);
double radius = 5.0; // 100 um diameter
MAKE_PTR_ARGS(SphereGeometryBoundaryCondition<2>, p_boundary_condition, (&cell_population, centre, radius));
simulator.AddCellPopulationBoundaryCondition(p_boundary_condition);
```

### Forces
Add a force to the simulation
```c++
#include "GeneralisedLinearSpringForce.hpp"

MAKE_PTR(GeneralisedLinearSpringForce<3>, p_force);
simulator.AddForce(p_force);
```

### Simulation Modifiers
Add some simulation modifiers
```c++
#include "SimpleTargetAreaModifier"
#include "VolumeTrackingModifier.hpp"
        
MAKE_PTR(SimpleTargetAreaModifier<2>, p_growth_modifier);
MAKE_PTR(VolumeTrackingModifier<2>, p_volume_modifier);
simulator.AddSimulationModifier(p_growth_modifier);
simulator.AddSimulationModifier(p_volume_modifier);
```

### Running the Simulation
Run the simulation
```c++
simulator.Solve();
```
