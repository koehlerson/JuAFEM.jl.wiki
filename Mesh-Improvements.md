General Idea: Factor out mesh out of the framework - enforce modularity. 
From a software perspective we can cleanly separate the mesh from the actual finite element code, as we can see the mesh as some kind of dependency.
Having the mesh as a fully separate entity we can reuse more infrastructure if we interchange the actual mesh implementation, e.g. if we exchange the current simple, conforming, "Lagrangian mesh" with spline based meshes or non-conforming meshes.
Tendencially we should also change the interface for accessing mesh information to be e.g. of the form "faces(element, grid)" as may allow optimizations for non-trivial grid types (e.g. distributed grids or nc grids).
This modularity also helps with mixed-element meshes, as we can eliminate the dependency between the ansatz and reference element type.
Decoupling the further allow invariance between used tensor package (e.g. no tensor package, tensors.jl, tullio.jl)

## Problems with Current Approach

### Conceptual Problems
1. Redundancy of geometric basis in problems with multiple fields -> Error prone, since for using different ansatz/test orders we must always enforce manually that we use the correct geometric ansatz for each field.
1. There is a hard dependency between mesh geometry and geometric interpolation anyway.
1. Incompatible with non-nodal FEM (e.g. H(curl) problems)

### Current examples
1. Also error prone from developer perspective 
    * https://github.com/KristofferC/JuAFEM.jl/pull/316
    * https://github.com/KristofferC/JuAFEM.jl/pull/317
    * https://github.com/KristofferC/JuAFEM.jl/pull/320
1. Local coordinate and element search somewhat dependent on "Cell*Values", we need the geometric basis functions here
    * https://github.com/Ljon4ik4/FEMRefinements.jl/blob/main/examples/HeatEquation.jl#L90-L122

### Problems regarding user code
1. For AMR on nonlinear geometry we need the geometric ansatz within the mesh