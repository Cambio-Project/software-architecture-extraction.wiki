This section is about what this tool can do from the given traces.
Furthermore, it is shortly mentioned how it is implemented.

For details on how to use the tool, see at the [Step by Step Instruction](https://github.com/Cambio-Project/software-architecture-extraction/wiki/Step-by-Step-Instruction).

# Basic functionality
This section is about how the basic structure of the architectural model is extracted out of the traces.

### Service Detection
This tool extracts the microservices out of the given traces.
In addition to that, the instances of each service are counted.

Each span contains the respective service name and an ip-address.
If a span contains a new name that means a new service is found.
If a known name with a new ip-address is found that means a new instance is found.

### Operation Detection
Each span contains the call of an operation of a service and the respective service name.
Therefore, the operation can be added to the service as an offered operation (if it wasn't found before).

### Dependency Detection
Each trace contains a hierarchy of operation calls.
If an operation a2 is a direct child of the operation a1 that means a1 calls a2.

The dependencies of an operation are calculated according to the trace hierarchy.
Each span contains an operation call.
After that, the tool will search for the parent of the operation and will add a dependency to the found parent (if the dependency wasn't found before).

Sometimes spans representing a HTTP GET-request or similar, sit in between the actual child and parent span. This tool allows to set a regular expression that specifies the name of the spans that should be ignored. With that HTTP requests will not appear in the architectural model.
For more details, have a look at the [Step by Step Instruction](https://github.com/Cambio-Project/software-architecture-extraction/wiki/Step-by-Step-Instruction).

# Resilience Pattern Detection
Resilience patterns are further characteristics of a microservice-application. A service can implement different resilience patterns. 
They are part of the MiSim architectural model.
For further details on how MiSim uses these patterns, have a look at the [Resilience Mechanisms of MiSim](https://github.com/Cambio-Project/resilience-simulator/wiki/ResilienceMechanisms).

### Circuit Breaker
Circuit Breakers can be extracted via custom tags.
If a custom tag `pattern.circuitBreaker` has `true` as value, a circuit breaker with a default implementation is added to the architectural model.
Have a look at the [Trace Format Descritpion](https://github.com/Cambio-Project/software-architecture-extraction/wiki/Trace-Format-Description) for more details on custom tags.

### Load Balancer
This tools provides the feature of automatically recognizing a round-robin load balancer strategy by analyzing the order in which the different instances of a service are active by using a heuristic.
Load balancing in the real world mostly isn't perfect. The actual pattern can look a little bit different than a perfect round-robin pattern. Because of this the algorithm allows a small amount of errors in the pattern.

The other load balancer strategies can only be extracted via a custom tag.
If a custom tag `loadbalancer.strategy` with a valid value exists (in the trace), the value of it is used.
If a tag is specified, no round-robin detection will be performed for the corresponding service.
Have a look at the [Trace Format Descritpion](https://github.com/Cambio-Project/software-architecture-extraction/wiki/Trace-Format-Description) for more details on custom tags.

### Retries
If a retry of an operation happened during the time period that is covered by the trace data, this tool can automatically detect it.
Furthermore, if enough data is available, the characteristics of the backoff-function used by the retry are estimated:
For this, the tool measures the time intervals between the retries.
The intervals increase based on the backoff-function e.g., increase exponentially.
Using [scipy](https://scipy.org/) the tool tries to fit a linear and exponential function to the given time intervals and calculates which is more likely to be true.
- If an operation fails and is retried for a certain amount of times, but never succeeds, the number of calls till the retries are stopped is the maximum amount retries.
(If each operation always succeeds, the maximum retries is not calculatable)

Make sure that the errors are tracked in the traces for this feature to work.

# Resource-Demand-Estimation
This tools provides the feature of estimating the resource demand of an operation of a microservice.
In order to do this, the tool not only needs the response-times (which are retried from the traces).
Additionally, it needs knowledge about characteristics of the system where the microservice ran.

The tool needs the CPU-utilizations of each host in the time interval the microservice ran (or at least in the interval the host was active (i.e. operations ran on it)).
In case the information about the CPU-utilizations aren't accessible, there is a way of manually setting a representative value (see the [Step by Step Instruction](https://github.com/Cambio-Project/software-architecture-extraction/wiki/Step-by-Step-Instruction) for details).

With this information, the tool uses the library [LibREDE](https://se.informatik.uni-wuerzburg.de/software-engineering-group/tools/librede/) to calculate the estimations.
However, you need to install LibReDE yourself and provide a path to their cloned and built [repository](https://bitbucket.org/librede/librede/src/master/) while the extractor runs. (Have a look at the [LibReDE Installation Guide](https://github.com/Cambio-Project/software-architecture-extraction/wiki/LibReDE-installation-guide) for details on the installation)

# Overview of Extraction Methods
The Table below provides an overview of the extraction methods of all the different features.
The extraction methods are defined as follows:

**_Reliable_**: Feature can always be extracted, only attributes represented in the trace data will be
extracted (e.g.: the tool will not find operations that do not occur in the trace data)

**_Estimation_**: The values will be estimated based on data extracted from the traces

**_Heuristic_**: The feature will be detected using a heuristic algorithm

**_Instrumentation_**: The extraction process relies on a special instrumentation of the system (e.g. the specification of custom tags)

**_User Input_**: The value can only be set by the user through the command line interface

| **Feature**                          | **Extraction Method**            |
|--------------------------------------|----------------------------------|
| Services                             | Reliable                         |
| Instances                            | Reliable                         |
| Capacities                           | User Input                       |
| Load Balancer Strategy (Round-Robin) | Heuristic                        |
| Load Balancer Strategy (other)       | Instrumentation (custom tags)    |
| Operations                           | Reliable                         |
| Demand                               | Estimation (optional user input) |
| Circuit breaker                      | Instrumentation (custom tags)    |
| Circuit breaker configuration        | Default values                   |
| Retry                                | Heuristic                        |
| Retry configuration                  | Estimation                       |
| Dependencies                         | Reliable                         |
| Probability                          | Reliable                         |
| Latencies                            | Reliable*                        |

*Latencies are only extracted, if the calling span is a GET-request or similar (a span specified by a regular expression through
the user)