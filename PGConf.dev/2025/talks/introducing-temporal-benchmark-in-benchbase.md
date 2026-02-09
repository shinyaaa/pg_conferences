# Introducing a Temporal Benchmark in Benchbase

## Speaker
- **Name:** Paul Jungwirth
- **Affiliation:** N/A

## Abstract
To date there are no published benchmarks for temporal tables. Because temporal tables have a specific structure, with a PERIOD or range column storing application time, as well as special primary keys, foreign keys, and DML commands, existing benchmark schemas and workflows are not suitable for them. But as temporal databases become more mainstream and supported by major RDBMS vendors, the need is increasing. I designed a temporal schema and set of transactions and added it as a benchmark to CMU's Benchbase framework. This talk will give a brief introduction to Benchbase, then I'll show the benchmark I've designed. I'll discuss how I used it to compare three different implementations for Postgres's temporal foreign keys, showing the results I got and how I made sense of them with matplotlib, dstat/pcp, and bpftrace. I'll conclude with some lessons I learned about benchmarking methodology, especially how to iterate quickly, keep notes, and make things reproducible.

## Tags
- testing
- performance
- sql
- new-features

## Links
- [Schedule](https://www.pgevents.ca/events/pgconfdev2025/schedule/session/339/)
