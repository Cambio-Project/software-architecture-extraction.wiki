## Input Format Description

Our extractor only uses traces as input.
For some functionalities additional information about the microservice-system are required.
Usually, the additional information aren't retrievable from traces.
However, there is no need for static information like source-code.

We directly support three tracing formats:
- [Jaeger](https://www.jaegertracing.io/)
- [Zipkin](https://zipkin.io/)
- [OPEN.xtrace](https://github.com/spec-rgdevops/OPEN.xtrace) (this a general tracing format, e.g. [DynaTrace](https://www.dynatrace.com/) and [Kieker](https://kieker-monitoring.net/) can be converted to OPEN.xtrace, i.e. they're compatible with our tool, too)

There are two ways entering the traces:
- As .json files
- Via a HTTP-API (works only for Jaeger and Zipkin, more details, see)

The JSON