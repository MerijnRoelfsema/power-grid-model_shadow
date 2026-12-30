# How a calculation works

This page gives a short overview of what happens when you run a calculation with Power Grid Model. It covers two
topics: the main software parts involved in a calculation, and the path the data takes from input to output. Each
topic is covered in more depth on its own page, linked below.

The power grid model splits the user interface from the calculation engine. Users work in Python or another language.
The numerical work is done in a C++ core, and a C API is the only boundary between the two. Because of this split, the
core can be built and optimized independently, and any language that can load a shared library can use it.

## Main parts

A calculation from Python passes through three layers. Each layer contains or calls the next one.

| Part | Location | Role |
| - | - | - |
| Python library | `power_grid_model` | Feature-rich interface: datasets, validation, serialization |
| Python core wrapper | `power_grid_model._core` | Internal wrapper: memory management, errors, type conversion |
| Exposition-only module | `power_grid_model._core.power_grid_core` | Loads the shared library and exposes its symbols |
| C API | `power_grid_model_c` (shared library) | Stable system boundary: model, options, dataset handles |
| C++ core | `MainModel` (header-only C++) | Grid model, topology, and calculation logic |

```{mermaid}
graph TD
    subgraph PY[Python library power_grid_model]
        A[Datasets and validation]
        subgraph CW[Core wrapper _core]
            B[Memory and type conversion]:::secondary
            C[Exposition-only module]:::accent
        end
    end
    subgraph CAPI[C API power_grid_model_c]
        D[Model and dataset handles]:::secondary
        subgraph CPP[C++ core]
            E[MainModel]:::primary
        end
    end
    A --> B
    B --> C
    C -->|loads| D
    D -->|wraps| E
```

### Python wrapper

Most users only work with the public Python package. They build input data as dictionaries of NumPy structured arrays,
for example with {py:class}`power_grid_model.initialize_array`, and pass them to
{py:class}`power_grid_model.PowerGridModel`. Internally, the package uses a wrapper layer in `power_grid_model._core`.
This layer turns the arrays into dataset buffers and handles error reporting. It calls an exposition-only module that
loads the shared library through `CDLL`. The design of this layer is described in
[Design of the Python Wrapper Package](python-wrapper-design.md).

### C API

The C API is a shared object or DLL that contains the core implementation. It works with opaque handles. A model is
created with `PGM_create_model`, a calculation is run with `PGM_calculate`, and the model is released with
`PGM_destroy_model`. Calculation settings go into a separate `PGM_Options` object, which is created with
`PGM_create_options` and set with functions such as `PGM_set_calculation_type`, `PGM_set_calculation_method` and
`PGM_set_symmetric`. Because options are set one at a time and each new option gets a default value, new options can be
added without breaking existing callers. Input, update and output data cross the boundary as buffers in the format given
by the `PGM_meta_*` functions. See [Use Power Grid Model through C API](c-api.md) and
[Native Data Interface](native-data-interface.md).

### C++ calculation core

The core is a header-only C++ library. Its engine is the `MainModel`, which can be divided into an API part, a dispatch
part, the grid model and the calculation logic. The model state stores the component container together with the
derived topologies and the coupling between components and math models. For more detail, see
[Design of the Power Grid Model core](core-design.md). For how these layers fit with other interfaces (C and the
experimental C++ headers), see [High-level design](high-level-design.md).

## Calculation flow

Seen from Python, a power flow calculation has three user-facing steps: provide input data, construct the model, and
calculate.

```python
from power_grid_model import PowerGridModel, CalculationMethod
from power_grid_model.validation import assert_valid_input_data

assert_valid_input_data(input_data=input_data, calculation_type=CalculationType.power_flow)
model = PowerGridModel(input_data)  # optionally: system_frequency=60.0
output_data = model.calculate_power_flow(
    symmetric=True, error_tolerance=1e-8, max_iterations=20,
    calculation_method=CalculationMethod.newton_raphson,
)
```

Validation is optional, but it is recommended while you build a model; see [Data Validator](../user_manual/data-validator.md).
The result is again a dictionary of structured arrays, one per component type, such as node voltages and branch flows.

```{mermaid}
graph LR
    A[(Input Data)] -->|construct model| B[Grid Components]:::secondary
    B -->|calculate| C[Topology Construction]
    C --> D[Ybus Construction]
    D --> E[Math Solver]:::primary
    E -->|extract results| F[(Component Output Data)]:::accent
```

### Input and model construction

The input dataset holds the static attributes of every component, such as node rated voltages and line impedances. When
you construct a {py:class}`power_grid_model.PowerGridModel`, the data passes through the C API into the core. There, each
row becomes a power grid component in the component container. The dataset types (input, update, output) are described
in [Dataset Terminology](../user_manual/dataset-terminology.md), and the available components in
[Components](../user_manual/components.md).

### Power flow calculation

When a calculation is requested, the core runs a chain of modules. Each module covers its own field of expertise:

1. Electrical parameters are constructed from the components.
1. A general topology is built, which includes open connections and disabled components.
1. The topology is reduced. Links are merged on nodes, which splits the grid into topological nodes and substructures.
1. A mathematical topology is built from the reduced topology, so that matrices can be solved efficiently.
1. The $Y_{\text{bus}}$ matrix is assembled from the electrical parameters and the mathematical topology.
1. The solver turns $Y_{\text{bus}}$ into a solvable system of equations and solves it with the chosen calculation method.

In batch calculations, update data is applied to the components before each scenario. For calculation types, methods
and their options, see [Calculations](../user_manual/calculations.md). For guidance on reusing topology across
scenarios, see [Guidelines for performance enhancement](../user_manual/performance-guide.md).

### Output data

The mathematical solution is first mapped back to a macro-grid result. Topological node solving then expands it to the
full grid. Finally, a result is extracted for each component and written into the output buffers that the caller
provided. In Python, these buffers are the arrays in the returned dictionary. You can convert them to JSON or msgpack
with the functions described in [Serialization](../user_manual/serialization.md).

For a full, step-by-step example, see the [Quick Start](../quickstart.md).
