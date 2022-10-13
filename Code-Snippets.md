# Code Snippets
## Smart Pointers
Create a new object and hand it to a `boost::shared_ptr` i.e. the [RAII](https://en.cppreference.com/w/cpp/language/raii) resource management technique.
```
#include "SmartPointers.hpp"
#include "WildTypeCellMutationState.hpp"

MAKE_PTR(WildTypeCellMutationState, pMutationState);
```