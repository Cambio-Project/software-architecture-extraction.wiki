This section is about what this tool can do from the given traces.
Furthermore, it is shortly mentioned how it is implemented.

For details on how to use the tool, see at the [Step by Step instruction](https://github.com/Cambio-Project/software-architecture-extraction/wiki/Step-by-Step-instruction).

# Basic functionality
This section is about how the basic structure of the architectural model is extracted out of the traces.

### Services
This tool extracts the microservices out of the given traces.
In addition to that, the instances of each service are counted.

Each span contains the respective service name and an ip-adress.
If a span contains a new name that means a new service is found.
If a known name with a new ip-adress is found that means a new instance is found.

### Operations
Each span contains the call of an operation of a service and the respective service name.
Therefore, the operation can be added to the service as an offered operation (if it wasn't found before).

### Dependencies
Each trace contains a hierarchy of operation calls.
If an operation a2 is a direct child of the operation a1 that means a1 calls a2.

The dependecies of an operation are calculated according to the trace hierarchy.
Each span contains an operation call.
After that, the tool will search for the parent of the operation and will add a dependency to the found parent (if the dependency wasn't found before).

# Resilience Patterns
Resilience Patterns are further characteristics of a microservice-application.
For further details what these patterns mean, see [here](https://github.com/Cambio-Project/resilience-simulator/wiki/ResilienceMechanisms).

### Circuit Breaker
Circuit Breaker are implemented with custom tags.
If a custom tag `pattern.circuitBreaker` exists (in the trace), its content is added to the architectural model.
Look at the [Input-Format-Descritpion](https://github.com/Cambio-Project/software-architecture-extraction/wiki/Input-Format-Description) for more details on custom tags.

### Load Balancer
This tools provides the feature of automatically recognizing a round-robin pattern by analyzing the order of the occuring instances.
Due to the load balancing mostly isn't perfect like the idea of round-robin, even if a round-robin pattern is implemented, the algorithm allows a small amount of errors in the pattern.

If a custom tag of `loadbalancer.strategy` exists (in the trace), the value of it is used.
Look at the [Input-Format-Descritpion](https://github.com/Cambio-Project/software-architecture-extraction/wiki/Input-Format-Description) for more details on custom tags.

### Retries
This tool can calculate the following:
- This tool measures the times between the retries.
The times may follow a pattern, e.g., increase expontentially.
Using [scipy](https://scipy.org/) the tool tries to fit a linear and exponential function to the given times and calculates which is more likely to be true.
- If an operation fails and is retried for a certain amount of times, but never suceeds, the number of calls till the retries are stopped is the maximum retries.
(If each operation always succeeds, the maximum retries is not calculateable)

# Resource-Demand-Estimation
This tools provides the feature of estimating the resource demand of an operation of a microservice.
To do that the tool not only needs the response-times (which would be retrievable from the traces).
Additionally, it needs knowledge about characteristics of the system where the microservice ran.

The tool needs the cpu-utilizations of each host in the time intervall the microservice ran (or at least in the intervall the host was active (i.e. operations ran on it)).
In case the information about the cpu-utilizations aren't accessible, there is a way of manually setting a representative value (see at the [Step by Step instruction](https://github.com/Cambio-Project/software-architecture-extraction/wiki/Step-by-Step-instruction) for details).

With this information, we use the library [LibREDE](https://se.informatik.uni-wuerzburg.de/software-engineering-group/tools/librede/) to calculate the estimations.
However, you need to install LibReDE yourself and provide a path to their cloned and built [repository](https://bitbucket.org/librede/librede/src/master/) while the extractor runs. (See [here](https://github.com/Cambio-Project/software-architecture-extraction/wiki/LibReDE-installation-guide) for details for installation)