# Basic functionality

## Services

## Operations

## Dependencies

# Resilience Patterns

## Circuit Breaker

## Load Balancer

## Retries

# Resource-Demand-Estimation
Our extractor provides the feature of estimating the resource demand of an operation of a microservice.
To do that the extractor not only needs the response-times (which would be retrievable from the traces).
Additionally, it needs knowledge about characteristics of the system where the microservice ran.

By knowledge of the system we mean the cpu-utilizations of each host in the time intervall the microservice ran (or at least in the intervall the host was active (i.e. operations ran on it)).
With this information, we use the library [LibREDE](https://se.informatik.uni-wuerzburg.de/software-engineering-group/tools/librede/) to calculate the estimations.
However, you need to install LibReDE yourself and provide a path to their cloned and built [repository](https://bitbucket.org/librede/librede/src/master/) while the extractor runs.