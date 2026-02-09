# Revisiting XTM: A Practical Case Study Highlighting Its Needs

## Speaker
- **Name:** Yuya Watari
- **Affiliation:** N/A

## Abstract
Distributed transactions are essential in today's IT systems, and a number of state-of-the-art methods, such as global transaction managers (GTMs) and clock-based algorithms, have been proposed. While these provide high consistency, they sometimes exceed practical requirements, so users need lightweight methods that are well-balanced for their workloads. Ideally, such methods should be implemented as extensions, but PostgreSQL lacks transactional extensibility, so its core must be forked. A promising solution to this problem is the eXtensible Transaction Manager (XTM), which allows the replacement of core transactional APIs. Although proposed previously, XTM has yet to be implemented. This talk revisits XTM with a practical case study that demonstrates its potential to meet diverse user needs. The case study addresses inconsistency in a two-phase commit (2PC) protocol. Notably, the method relaxes the consistency to the minimum required level, ensuring its maintenance even when users bypass the coordinator and access shards directly. Experimental results using the SmallBank benchmark demonstrate its high throughput and low latency. Since balancing consistency and performance with meeting user-specific needs is crucial, this case study effectively highlights the need to rethink XTM. In this talk, I will first give an overview of the well-known distributed transactional methods and their implementation in PostgreSQL. I will then review XTM in detail and highlight its potential. Next, I will describe the case study at the source code level and discuss what extensibility is currently missing and how XTM can solve it. Lastly, I will explore the impact of these improvements on PostgreSQL.

## Tags
- internals
- extensions
- high-availability

## Links
- [Schedule](https://www.pgevents.ca/events/pgconfdev2025/schedule/session/293/)
