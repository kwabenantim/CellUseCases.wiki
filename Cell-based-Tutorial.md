# Overview

# Example
Make pointers to some cell properties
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

Generate a collection of cells
```c++
#include "CellsGenerator.hpp"

std::vector<CellPtr> cells;
CellsGenerator<UniformCellCycleModel, 2> cells_generator;
cells_generator.GenerateBasicRandom(cells, 4, p_transit_type);
```

Generate a mesh
```c++
#include "HoneycombMeshGenerator.hpp"
#include "MutableMesh.hpp"

HoneycombMeshGenerator mesh_generator(2, 2);
MutableMesh<2,2>* p_mesh = mesh_generator.GetMesh();
```

Create a 2D cell population object to connect mesh with cells
```c++
#include "NodeBasedCellPopulation.hpp"

NodeBasedCellPopulation<2> cell_population(mesh, cells);
```

Add output writers
```c++
#include "CellIdWriter.hpp"
#include "CellLabelWriter.hpp"
#include "CellVolumesWriter.hpp"

cell_population.AddCellWriter<CellIdWriter>();
cell_population.AddCellWriter<CellLabelWriter>();
cell_population.AddCellWriter<CellVolumesWriter>();
```



