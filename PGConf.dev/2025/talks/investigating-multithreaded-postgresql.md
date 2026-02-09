# Investigating Multithreaded PostgreSQL

## Speaker
- **Name:** Thomas Munro
- **Affiliation:** N/A

## Abstract
PostgreSQL has maintained a classic Unix forking server design since 1986. The original developers noted their intention to transition away from this model, stating the system "runs as one process for each active user" as a temporary expedient, with plans to implement "lightweight processes" and threading. This presentation provides a comprehensive examination of that long-deferred transition. It covers foundational concepts distinguishing processes from threads across operating systems; costs and benefits of the current multi-process architecture; feasible architectural alternatives with associated trade-offs; interconnections with major initiatives including executor redesign, asynchronous operations, and resource allocation; code structure modifications and their implications; comparative approaches used by competing database systems; specific subsystem challenges; strategies for maintaining simplicity; staged implementation pathways; user-facing consequences; impacts on the developer ecosystem; current experimental implementations; and concrete code-level work.

## Tags
- internals
- performance

## Links
- [Schedule](https://www.pgevents.ca/events/pgconfdev2025/schedule/session/436/)
