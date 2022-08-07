1. Run `source/model2arch.py` via a terminal or console.
1. Optional input of **previously created extraction**. Type path to the respective file or skip this input with `Enter`
    - Generic Model (pickle) (.dat)
    - MiSim-architecture (.json)
1. Input of **traces** (only if no previous extraction was entered in the step before) - for details on how the traces should look like see the [Input-Format-Description](https://github.com/Cambio-Project/software-architecture-extraction/wiki/Input-Format-Description).

    The traces can simply be entered by manually typing the path to the respective files one by one.
    If the trace type is either Jaeger or Zipkin, the respective HTTP-API can be used to fetch the traces.
    - Instructions to use Jaeger HTTP-API: `TODO`
    - Instructions to use Zipkin HTTP-API: `TODO`

1. Input whether **creating a model for MiSim or RESIRIO**.
1. Input whether **storing the Generic Model** in a format which can be read by the tool in another execution.
1. **Pattern** as Python-RegEx to handle certain spans specially.
1. Optional input of **network-latency** (only relevant if output architecture is for MiSim) as a positive integer.
1. Input whether the **custom-delay** should be constant (mean) or with standard derivation.
1. Input whether the **model** should be **analysed or validated**.