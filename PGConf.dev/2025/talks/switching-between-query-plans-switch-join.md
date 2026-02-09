# Switching between query plans in real time (Switch Join)

## Speaker
- **Name:** Alena Rybakina
- **Affiliation:** N/A

## Abstract
The PostgreSQL optimizer works well and generates optimal plans for most cases, but for some specific queries, when the optimizer underestimates cardinality, it can generate a query plan that is so suboptimal that the execution time can be prolonged. In some extreme cases, the query execution time becomes so long that it becomes virtually impossible to wait for the query to complete to use the EXPLAIN ANALYZE tool to figure out what went wrong. The mechanism of switching between query plans, similar to Adaptive Query Processing in Microsoft SQL Server, switches from the Nested Loop node to a backup node with a more efficient algorithm - HashJoin or MergeJoin, if an underestimation error occurs. After executing the left subnode of NestedLoop and scanning it, upon accurately determining the underestimation error, the system switches to the identical node of HashJoin and MergeJoin, and saves the results using materialization. This can lead to faster query execution by switching to a more efficient algorithm for big data in time. The session covers design principles of this technology in the PostgreSQL optimizer, its settings, and practical applications with examples.

## Tags
- planner
- executor
- query-optimization

## Links
- [Schedule](https://www.pgevents.ca/events/pgconfdev2025/schedule/session/346/)
