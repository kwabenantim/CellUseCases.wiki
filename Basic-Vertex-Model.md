## Summary
[TestBasicMesh.hpp](https://github.com/kwabenantim/CellUseCases/blob/main/test/basic/TestMeshBasic.hpp)

| Item            | Setting |
| --------------- | ----------- |
| Model type      | Vertex Model |
| Centre/Polygons | Polygons |
| Lattice         | Off-Lattice |
| Dimensions      | 2D |
| Layers          | Monolayer |
| Proliferation   | Transit type |
| Mesh            | Honeycomb |
| Cell cycle      | Uniform random |
| Force           | Generalised linear spring |
| Other           | Voronoi Tessellation |

## C++ code
```C++
#include <cxxtest/TestSuite.h>
#include "AbstractCellBasedTestSuite.hpp"
#include "SmartPointers.hpp"

#include "CellsGenerator.hpp"
#include "TransitCellProliferativeType.hpp"
#include "UniformCellCycleModel.hpp"
#include "HoneycombMeshGenerator.hpp"
#include "OffLatticeSimulation.hpp"
#include "MeshBasedCellPopulation.hpp"
#include "GeneralisedLinearSpringForce.hpp"
#include "VoronoiDataWriter.hpp"

#include "FakePetscSetup.hpp"

class TestMeshBasic : public AbstractCellBasedTestSuite
{
public:
  void TestMeshBasedMonolayer()
  {
    HoneycombMeshGenerator generator(2, 2);
    MutableMesh<2,2>* p_mesh = generator.GetMesh();

    std::vector<CellPtr> cells;
    MAKE_PTR(TransitCellProliferativeType, p_transit_type);
    CellsGenerator<UniformCellCycleModel, 2> cells_generator;
    cells_generator.GenerateBasicRandom(cells, p_mesh->GetNumNodes(), p_transit_type);

    MeshBasedCellPopulation<2> cell_population(*p_mesh, cells);

    cell_population.AddPopulationWriter<VoronoiDataWriter>();

    OffLatticeSimulation<2> simulator(cell_population);
    simulator.SetOutputDirectory("MeshBasedMonolayer");
    simulator.SetEndTime(10.0);

    simulator.SetSamplingTimestepMultiple(12);

    MAKE_PTR(GeneralisedLinearSpringForce<2>, p_force);
    simulator.AddForce(p_force);

    simulator.Solve();

    TS_ASSERT_EQUALS(cell_population.GetNumRealCells(), 8u);
    TS_ASSERT_DELTA(SimulationTime::Instance()->GetTime(), 10.0, 1e-10);
  }
};
```

## Python pseudocode
```Python

from chaste.mesh import HoneycombMeshGenerator
from chaste.cell_based import CellsGenerator
from chaste.cell_based import TransitCellProliferativeType
from chaste.cell_based import UniformCellCycleModel
from chaste.cell_based import OffLatticeSimulation
from chaste.cell_based import MeshBasedCellPopulation
from chaste.cell_based import GeneralisedLinearSpringForce
from chaste.cell_based import VoronoiDataWriter

import petsc4py

mesh_generator = HoneycombMeshGenerator(2, 2)
mesh = mesh_generator.GetMesh()

cells_generator = CellsGenerator(UniformCellCycleModel, 2)
cells = cells_generator.GenerateBasicRandom(mesh.GetNumNodes(), TransitCellProliferativeType)

MeshBasedCellPopulation2D = MeshBasedCellPopulation(2)
cell_population = MeshBasedCellPopulation2D(mesh, cells)

cell_population.AddPopulationWriter(VoronoiDataWriter)

OffLatticeSimulation2D = OffLatticeSimulation(2)
simulator = OffLatticeSimulation2D(cell_population)

simulator.SetOutputDirectory("MeshBasedMonolayer")
simulator.SetEndTime(10.0)
simulator.SetSamplingTimestepMultiple(12)

GeneralisedLinearSpringForce2D = GeneralisedLinearSpringForce(2)
simulator.AddForce(GeneralisedLinearSpringForce2D)

simulator.Solve();

assert cell_population.GetNumRealCells() == 8
assert round(SimulationTime.GetTime() - 10.0, 10) == 0
```
