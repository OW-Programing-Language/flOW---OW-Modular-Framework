# Native flOW

The LLVM-native lifecycle is an independent procedural service graph in
`src/native/Flow.ow`. It compiles with OW's integer/string array subset and
does not depend on interpreter-only Module or App classes.

Create `graph = flow_native_graph()` and `names = array(33,"")`.
Register every service, then declare requirements by name; check each return.
`flow_native_plan(graph)` produces a deterministic dependency-ordered list
or an empty array if the graph is cyclic. Do not mutate a graph after planning.

Create a lifecycle record with `flow_native_lifecycle()` and begin with the
plan. Call `flow_native_next_start`, dispatch the service's start hook
statically in your application, and acknowledge with `flow_native_started`.
A negative result triggers reverse-order rollback of successful starts.
For normal shutdown call `flow_native_shutdown`, dispatch each
`flow_native_next_stop` and acknowledge with `flow_native_stopped`.

This stage covers 32 services, dependency order, startup rollback and reverse
shutdown. It does not provide dynamic callbacks, service objects, runtime
module loading, hot reload or the full class-based App API. The application
owns concrete service state and static dispatch.
