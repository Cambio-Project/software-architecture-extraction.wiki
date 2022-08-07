Our extractor only uses traces as input.
For some functionalities additional information about the microservice-system are required.
Usually, the additional information aren't retrievable from traces (more information about that later).
However, there is no need for static information like source-code.

We directly support three tracing formats:
- [Jaeger](https://www.jaegertracing.io/)
- [Zipkin](https://zipkin.io/)
- [OPEN.xtrace](https://github.com/spec-rgdevops/OPEN.xtrace) (this a general tracing format, e.g. [DynaTrace](https://www.dynatrace.com/) and [Kieker](https://kieker-monitoring.net/) can be converted to OPEN.xtrace, i.e. they're compatible with our tool, too)

There are two ways entering the traces:
- As .json-files
- Via an HTTP-API (works only for Jaeger and Zipkin - for more details, see [here](https://github.com/Cambio-Project/software-architecture-extraction/wiki/Overview-of-functionalities))

The actual json format varies from trace types.
In the following, there is a description on how the .json-files have to look like to be read by our tool.

- For Jaeger: `{"data":[trace1, trace2, ...]}` while *traceX* is a json-object containing a single trace (e.g. single trace: `{"traceId":123, "spans":[...], ...}`).
- For Zipkin: `[trace1, trace2, ...]` while *traceX* is a json-array containing a single trace (e.g. single trace: `[{"traceId":234, ...}, {"traceId":345, ...}, ...]`.
- For OPEN-xtrace: `[trace1, trace2, ...]` while *traceX* is a json-object containing a single trace (e.g. single trace: `{"rootOfTrace": {...}, ...}`.

Our extractor handles any number greater than one of input files while each file contains any number greater than one of traces.
Note that each files has to contain traces of the same type.
