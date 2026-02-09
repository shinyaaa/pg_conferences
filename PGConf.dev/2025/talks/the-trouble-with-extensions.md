# The trouble with extensions

## Speaker
- **Name:** Marco Slot
- **Affiliation:** N/A

## Abstract
Extensions are one PostgreSQL's most powerful features, yet they are fraught with peril. Extension versions that don't match the binaries, incompatibility between extensions in hooks, the database vs. cluster mismatch, search_path overloading and other privilege escalation attacks, multi-PG-version challenges, non-deterministic extension dependency upgrades, the impossibility of creating an extension-level background worker, and many other problems underpin extension development. This talk will go through the structural problems that PostgreSQL extension developers face if they wish to build reliable, sustainable extensions, deriving from a decade of working on extensions such as Citus, pg_cron, and many others.

## Tags
- extensions
- security

## Links
- [Schedule](https://www.pgevents.ca/events/pgconfdev2025/schedule/session/410/)
