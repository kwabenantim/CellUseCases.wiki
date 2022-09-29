## Basic Vertex Model

[TestBasicMesh.hpp](https://github.com/kwabenantim/CellUseCases/blob/main/test/basic/TestMeshBasic.hpp)

Type: off-lattice, cell-centre, vertex-model, voronoi-tessellation, 2D, monolayer, mesh

### C++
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

### Python
```Python
import chaste
```
