1. Run `source/model2arch.py` via a terminal or console.

1. Optional input of **previously created extraction**. Type path to the respective file or skip this input with `Enter`.
    - Generic Model (pickle) (.dat)
    - MiSim-architecture (.json)

1. Input of **traces** (only if no previous extraction was entered in the step before) - for details on how the traces should look like see the [Input-Format-Description](https://github.com/Cambio-Project/software-architecture-extraction/wiki/Input-Format-Description).

    The traces can simply be entered by manually typing the path to the respective files one by one.
    After all files were entered finish the trace input with `Enter`.
    Instead, if the trace type is either Jaeger or Zipkin, the respective HTTP-API can be used to fetch the traces.
    - Instructions to use Jaeger HTTP-API: `TODO`
    - Instructions to use Zipkin HTTP-API: `TODO`

1. Input of which type the **output architecture** should be. Input must be one of the following:
    - MiSim
    - RESIRIO

1. Input whether **storing** the **Generic Model** in a format which can be read by this tool during a future execution. (yes or no)

1. Additional **RESIRIO settings**. (Input only if output architecture is RESIRIO)
    - RESIRIO export type (either .js or .json)
    - Output graph should be lightweight (yes or no)
    - Output architecture file should be print pretty (yes or no)

1. Input of **Pattern** as Python-RegEx to ignore spans which names matches the given pattern. (Input only if there were traces as input before)

    Skipping this will result in the use of a default Pattern, depending on the used trace type.
    It's ^GET$ for Jaeger and ^get$ for Zipkin.
    We don't provide a default pattern for OPEN.xtrace.

1. Optional input of **network-latency**. (Input only if output architecture is for MiSim)

1. Input whether the **custom-delay** should be constant (mean) or with standard derivation. (Input only if output architecture is for MiSim)

1. Input whether the **model** should be **analysed** and or **validated**. (Validation of architecture only possible when output architecture is for RESIRIO)

Now the basic input for the extractor tool is finished.
In the following we describe the input for further functionalities.
It's needed, because this input isn't retrievable from the previosly entered model or traces.

1. Input of the capacity of the instances of each service of the microservice-application.
Type one of the following:
    - \<Positive integer\> to set as default for all services. (e.g. simply "1000")
    - "manual" to manually enter a capacity for each service (the command line interface will ask for a positive integer for each service one by one)
    - \<Path to csv-file\> which contains the capacities of each service.
    E.g. a csv-file with capacities for the services A, B, C, D.
    ```
    A, 1000
    B, 760
    C, 800
    D, 1100
    ```

1. Resource-Demand-Estimation
    - \<Positive integer\> to set as default demand for all operations. (e.g. simply "100")
    - "manual" to manually enter a demand for each operation (analogue to manual input of capacities)
    - "y" to use LibReDE to estimate a value for the demand for each operation. Look [here](https://github.com/Cambio-Project/software-architecture-extraction/wiki/LibReDE-installation-guide) on how to install LibReDE.


