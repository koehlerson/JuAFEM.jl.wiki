General Idea: Factor out mesh out of the framework - enforce modularity.

## Problems with Current Approach

### Conceptual Problems
1. Redundancy of geometric basis in problems with multiple fields -> Error prone, since for using different ansatz/test orders we must always enforce manually that we use the correct geometric ansatz for each field.
1. There is a hard dependency between mesh geometry and geometric interpolation anyway.

### Current examples
1. Also error prone from developer perspective 
    * https://github.com/KristofferC/JuAFEM.jl/pull/316
    * https://github.com/KristofferC/JuAFEM.jl/pull/317
    * https://github.com/KristofferC/JuAFEM.jl/pull/320
1. Local coordinate and element search somewhat dependent on "Cell*Values", we need the geometric basis functions here
    * https://github.com/Ljon4ik4/FEMRefinements.jl/blob/main/examples/HeatEquation.jl#L90-L122

### Problems regarding user code
1. For AMR on nonlinear geometry we need the geometric ansatz within the mesh