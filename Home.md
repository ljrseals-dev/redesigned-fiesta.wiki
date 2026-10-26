Brute Genius

Brute Genius is an open-source MCP (Model Context Protocol) server that performs exhaustive combinatorial search over discrete, finite search spaces. It is designed to enumerate the full Cartesian product of a given set of parameter values, evaluate every combination against a registered objective function, and return a ranked list of results. Unlike heuristic or sampling-based optimizers, Brute Genius does not prune or approximate; its design goal is guaranteed optimality within a bounded search space.

Overview

Brute Genius operates as a server compatible with MCP clients such as Claude Desktop, Cursor, and Copilot. It exposes a set of tools for planning, launching, monitoring, retrieving, and terminating exhaustive searches. The server can be run locally via standard MCP transport or remotely over HTTP.

The project positions itself as a category-specific tool for scenarios where a suboptimal answer is unacceptable and the search space is small enough to enumerate within hard limits. It is not a general-purpose optimizer and is explicitly bounded to prevent combinatorial explosion.

Architecture

Brute Genius is implemented as an MCP server with the following characteristics:

· Exhaustive enumeration: Computes the full Cartesian product of a discrete search space.
· Parallel execution: Shards combinations across up to 64 compute nodes.
· Objective scoring: Evaluates each combination against an objective function drawn from a restricted registry.
· Ranked output: Returns results sorted by objective score.
· MCP-native integration: Works with Claude Desktop, Cursor, Copilot, and other MCP-compatible clients.
· Remote mode: Supports HTTP transport for remote deployment.

Workflow

A typical Brute Genius workflow proceeds through the following stages:

1. Planning (brute_genius_plan): The client submits a search-space definition and a maximum cost ceiling (max_cost_usd). The server computes the Cartesian product size and estimates computational cost. If the estimate exceeds the ceiling, the plan is rejected.
2. Launch (brute_genius_launch): An approved plan is executed, distributing combinations across up to 64 nodes.
3. Monitoring (brute_genius_status): The client can query progress.
4. Retrieval (brute_genius_results): The client retrieves the ranked list of scored combinations.
5. Termination (brute_genius_kill): The client can immediately terminate all nodes associated with a given plan_id.

An additional tool, xpu_probe, is provided for probing accelerator availability.

Safety and Cost Controls

Because exhaustive search can consume substantial compute resources and incur real monetary cost, Brute Genius includes several enforced safeguards:

· Mandatory cost pre-check: brute_genius_plan rejects any estimate above the user-specified max_cost_usd.
· Hard resource caps: The system enforces a maximum of 64 nodes and a maximum of 10⁹ combinations.
· Emergency stop: brute_genius_kill terminates all nodes associated with a plan_id.
· Code isolation: Objective functions are restricted to a predefined registry; caller-supplied code is never executed on compute nodes.
· Explicit cost warning: Project documentation states that the tool can spend real money quickly and that planning should precede launching.

Limitations

Brute Genius is intentionally bounded and is not suitable for all optimization problems. Its principal limitations include:

· Combinatorial explosion: The 10⁹-combination cap is reached quickly with even modest parameter dimensions.
· Cost proportionality: Computational cost scales with the number of combinations and nodes.
· No heuristic acceleration: The tool cannot exploit problem structure, gradients, or domain knowledge to reduce the search space.
· Narrow applicability: It is designed for finite, discrete spaces where exhaustive enumeration is feasible and guaranteed optimality is required.

Positioning

Brute Genius is marketed as a specialized instrument for guaranteed-optimal search within a bounded space. It is distinguished from constraint-programming solvers, which use pruning and propagation, and from genetic or heuristic solvers, which sample populations and provide no optimality guarantee. The project explicitly frames its value as certainty rather than efficiency, and it warns that using it outside its intended scale is inappropriate.

See Also

· Model Context Protocol
· Combinatorial search
· Cartesian product
· Constraint programming
· Heuristic optimization