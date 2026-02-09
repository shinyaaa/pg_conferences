# Designing and implementing a monitoring feature in PostgreSQL

## Speaker
- **Name:** Rahila Syed
- **Affiliation:** N/A

## Abstract
This talk will provide a detailed explanation of designing, implementing, and evaluating a new monitoring feature that delivers dynamic, on-demand statistics in core PostgreSQL. I will start by describing the monitoring subsystem in PostgreSQL, focusing on the different types of statistics it provides, such as cumulative and dynamic statistics systems. I will then demonstrate how to design and implement a monitoring feature for reporting memory context statistics. This includes discussing how and when to collect statistics, updating shared memory, and defining SQL views for the collected data. Additionally, I will explore the use of dynamic shared memory for managing non-fixed-amount statistics, with a comparison between Dynamic Shared Areas (DSAs) and Dynamic Shared Memory (DSMs). I will illustrate methods for measuring and minimizing the overhead associated with collecting such statistics, highlighting trade-offs such as response time of the monitoring query versus its memory consumption. Finally, I will describe the iterative journey of designing this system, examining various design iterations and the pros and cons of each approach.

## Tags
- monitoring
- internals

## Links
- [Schedule](https://www.pgevents.ca/events/pgconfdev2025/schedule/session/385/)
