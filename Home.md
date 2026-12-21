# Git Rev News interview finder

[Problem statement](https://github.com/tossconf/TossHack26-ProblemStatements/issues/18) | [Issues](https://github.com/godisai-in/gitrevnews-interview-finder/issues) | [Project board](https://github.com/orgs/godisai-in/projects/13)

This is the intended approach. It is a starting point: change it through discussion on an issue.

## What we are building

A tool that suggests Git contributors who have not yet been interviewed in Git Rev News, including reviewers and translators.

## Intended approach

1. Build the already-interviewed list from the past issues of Git Rev News.
2. Read commits and trailers (`Reviewed-by`, `Acked-by`) from the Git repository, and translators from the `po/` history.
3. Read the mailing list from the public-inbox mirror on lore.kernel.org rather than scraping pages.
4. Merge identities with `.mailmap` first.
5. Rank with a simple, documented score by recency and contribution type. Editors decide; the tool only suggests.
6. Keep collected personal data out of the repository.

## Design

```mermaid
flowchart LR
    A[git.git history] --> M[Merge identities]
    B[Release notes] --> M
    C[Mailing list mirror] --> M
    M --> D[(Local SQLite)]
    R[Past interviews] --> D
    D --> S[Filter interviewed and rank]
    S --> O[CLI list]
    S --> W[Optional web view]
```

Data: `person`, `identity(person, name, address)`, `contribution(person, type, date, source)`, `interview(person, issue)`.

## Sample workflow

```mermaid
sequenceDiagram
    actor Editor
    participant CLI
    participant Sources
    participant DB
    Editor->>CLI: update
    CLI->>Sources: Fetch only what is new
    CLI->>DB: Store contributions
    Editor->>CLI: suggest --type review --since 6m
    CLI->>DB: Exclude interviewed, rank
    CLI-->>Editor: Names, contribution types, recent activity
```

## Plan

| Stage | Issues | Done when |
|---|---|---|
| Interviewed list | [1](https://github.com/godisai-in/gitrevnews-interview-finder/issues/1) | Matches a hand check of several issues |
| Sources | [2](https://github.com/godisai-in/gitrevnews-interview-finder/issues/2), [3](https://github.com/godisai-in/gitrevnews-interview-finder/issues/3), [4](https://github.com/godisai-in/gitrevnews-interview-finder/issues/4) | Contributions are stored with their type |
| Ranking | [5](https://github.com/godisai-in/gitrevnews-interview-finder/issues/5), [6](https://github.com/godisai-in/gitrevnews-interview-finder/issues/6), [7](https://github.com/godisai-in/gitrevnews-interview-finder/issues/7) | A filtered candidate list is printed |
| Automation | [8](https://github.com/godisai-in/gitrevnews-interview-finder/issues/8), [9](https://github.com/godisai-in/gitrevnews-interview-finder/issues/9) | Runs monthly; web view if time allows |

## Open questions

- How far back should activity be counted?
- Should people be able to ask to be left out?
- What score do the editors find useful?
