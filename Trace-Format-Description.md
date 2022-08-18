This tool directly supports three tracing formats:
- [Jaeger](https://www.jaegertracing.io/)
- [Zipkin](https://zipkin.io/)
- [OPEN.xtrace](https://github.com/spec-rgdevops/OPEN.xtrace) (this is a general tracing format, e.g., [DynaTrace](https://www.dynatrace.com/) and [Kieker](https://kieker-monitoring.net/) can be converted to OPEN.xtrace, i.e., they're also compatible with this tool)

There are two ways entering the traces:
- As .json-files manually entered at runtime.
- Via the HTTP API of the Jaeger or the Zipkin client.
    - The Jaeger client has to be accessible at http://localhost:16686/
    - The Zipkin client has to be accessible at http://localhost:9411/

The actual json format varies from trace types.
In the following, there is a description on how the .json-files have to look like to be compatible with our tool.

- For Jaeger:
    ```
    {
        "data":[
            trace1,
            trace2,
            ...
        ]
    }
    ```
    where *traceX* is a json-object containing a single trace.
    E.g. single trace:
    ```
    {
        "traceId":1234567890,
        "spans":[
            ...
        ],
        "processes":{
            ...
        }
    }
    ```
- For Zipkin:
    ```
    [
        trace1,
        trace2,
        ...
    ]
    ```
    where *traceX* is a json-array containing a single trace. E.g. single trace:
    ```
    [
        {
            "traceId":2345678901,
            ...
        },
        {
            "traceId":3456789012,
            ...
        },
        ...
    ]
    ```
- For OPEN-xtrace:
    ```
    [
        trace1,
        trace2,
        ...
    ]
    ```
    where *traceX* is a json-object containing a single trace.
    E.g. single trace:
    ```
    {
        "rootOfTrace": {
            ...
        },
        ...
    }
    ```
---
The tool is able to read specific custom tags in traces. The custom tags are optional.
If you wish to set these tags, you have to manually specify them during the instrumentation of your system.
The supported tags are:
- `loadbalancer.strategy` to set the load balancer strategy of a service. (Can be `random`, `round_robin`, `round_robin_fast`, `utilization`, or `even`)
    
    The load balancing strategy of a service will be set to one of these five strategies according to the tag value.
    A tag always takes precedence over the round-robin strategy detection heuristic.

    Since the load balancer of a microservice typically lives outside of the microservice application, it is difficult to know from the application point 
    of view which kind of strategy the load balancer currently uses. Nevertheless, this is necessary in order to generate the custom tag of the trace.
    During our testing of this approach we solved this problem by adding the load balancer strategy as an environment variable of the container the service is running in.
    This variable can then be seen by the microservice application which allows the generation of the corresponding tag value.

- `pattern.circuitBreaker` to set a circuit breaker of a service. (Can be `true` or `false`)
    
    If `pattern.circuitBreaker` is set to `true`, this tool will add a circuit breaker with default values, namely:
    |circuit breaker property | default value|
    |---------------------------|----|
    |rolling_window | 10|
    |request_volume_threshold | 20|
    |error_threshold_percentage | 0.5|
    |threshold | 0.5|
    |timeout | 1|
    |sleep_window | 5|
---
Our extractor handles any number (greater than zero) of input files while each file contains any number (greater than zero) of traces.

Important!
- Every file has to contain traces of the same type.
- Make sure that you do not enter the same trace twice for the same extraction.
- This tool is only able to detect retry-patterns if the trace tracks errors in the first place.
