# 7bots-archimate

ArchiMate model output for the 7bots MVP. Written by the ingestion agents in [7bots-mvp](https://github.com/abdelrahman-mohammad/7bots-mvp).

## Layout

```
systems/<system-id>/as-is/
├── motivation/
├── strategy/
├── business/
├── application/
└── technology/
```

One JSON file per ArchiMate element, in the folder matching its layer. The MVP covers a single fictional legacy system, `claims-system`.

## How changes arrive

Agents commit to a feature branch and open a pull request. A human reviews the diff and merges. That merge is the approval gate, so `main` is always the reviewed baseline.
