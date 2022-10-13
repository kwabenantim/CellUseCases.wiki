# Code Snippets
## Smart Pointers

Create a new object and hand it to a `boost::shared_ptr` i.e. the [RAII](https://en.cppreference.com/w/cpp/language/raii) resource management technique:
```c++
#include "SmartPointers.hpp"
#include "WildTypeCellMutationState.hpp"

MAKE_PTR(WildTypeCellMutationState, pMutationState);
```

Alternatively:
```c++
#include <boost/smart_ptr/make_shared.hpp>

boost::shared_ptr pMutationState = boost::make_shared<WildTypeCellMutationState>();
```

Creating a new object with constructor arguments:
```c++
#include "Cell.hpp"
#include "UniformCellCycleModel.hpp"

UniformCellCycleModel* pCellCycleModel = new UniformCellCycleModel; // normal pointer
MAKE_PTR_ARGS(Cell, pCell, (pMutationState, pCellCycleModel));
```

Alternatively:
```c++
boost::shared_ptr pCell = boost::make_shared<Cell>(pMutationState, pCellCycleModel);
```