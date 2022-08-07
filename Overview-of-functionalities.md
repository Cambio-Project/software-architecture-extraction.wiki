1. Optional input of previously created extraction.
    - Generic Model (pickle)
    - MiSim-architecture
2. Input of traces (if no previous extraction was entered) - also look at the [input-format-description](https://github.com/Cambio-Project/software-architecture-extraction/wiki/Input-Format-Description). If the desired trace type is either Jaeger or Zipkin then the respective HTTP-Api can be used to fetch the traces (in comparison to entering the the path to each file)

3. Input whether creating a model for MiSim or RESIRIO.
4. Input whether the Generic Model in a format which can be read by the tool in another execution.
5. Pattern as Python-RegEx to handle certain spans specially.
6. Optional input of network-latency (only relevant if output architecture is for MiSim) as a positive integer.
7. Input whether the custom-delay should be constant (mean) or with standard derivation.
8. Input whether the model should be analysed or validated.



