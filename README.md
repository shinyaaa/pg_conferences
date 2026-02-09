# pg_conferences

A repository for aggregating PostgreSQL conference talk information and analyzing CFP (Call for Papers) trends.

## Directory Structure

```
<conference>/<year>/
  talks/    # Talk information (Markdown)
  slides/   # Presentation slides (PDF)
```

## Talk Markdown Format

```markdown
# Talk Title

## Speaker
- **Name:** Shinya Kato
- **Affiliation:** Example Corp

## Abstract
Talk description...

## Tags
- performance
- indexing

## Links
- [Slides](../slides/talk-slug-title.pdf)
- [Video](https://...)
```

- File names use slug format (e.g., `advanced-logical-replication.md`)
- File names (without extension) should match between `talks/` and `slides/`
- Tags must be defined in `tags.yml`
