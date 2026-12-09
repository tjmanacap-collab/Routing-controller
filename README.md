# Routing Controller and Forwarding Tables

A controller that rebuilds every router's forwarding table when links fail or recover. Each update is published as one complete snapshot.

## What I built
`RoutingController.handle` and `ForwardingTableBuilder.build` in `cpe.java`.

## Provided by the course
The Dijkstra solver, graph storage, snapshot store, JSON and socket handling, the unit tests and the topology simulator.

## Build and run
Requires Java 21, plus Python 3 for the simulator.

```bash
javac --release 21 cpe.java ForwardingTests.java
java ForwardingTests

# Simulator: start the engine, then run the second command in another terminal
java --source 21 cpe.java 8080
python3 TopologySimulator.py --port 8080
```

## Sample output
```
9/9 cases passed
PASS  initial tables (generation 1)
PASS  generation 2: R4-R5 down
PASS  generation 3: R2-R3 down
PASS  generation 4: R5-R4 up
PASS  generation 5: R2-R3 up
PASS  rejection preserves installed state
```
