# HouseMe! — platform

**Owner:** Joensley
**Project board:** https://github.com/users/Yayky/projects/1
**Documents:** https://github.com/Yayky/houseme-docs

Requirement IDs below refer to `docs/ANALYSIS.md` section 6 in the docs repo. How each one is meant to
work is in `docs/DESIGN.md`. When something here disagrees with the design, fix the design too — a
design document nobody updates stops being evidence.

**Requirements owned here:** M11, M14, S4, S6, M19

## What lives here

Broker, ingest service, database and the GNS3 network.

```
broker/      Mosquitto config
ingest/      subscribe, validate, store, derive
db/          schema.sql and migrations
gns3/        topology export and per-device configs
```

## Interfaces you own, and who depends on them

| Interface | Consumed by | Rule |
| --- | --- | --- |
| Database schema | Vivien's API reads it directly | **The schema is yours.** Publish changes, do not improvise them |
| Broker topics and credentials | Firmware publishes to them | Match `DESIGN.md` 6.1 exactly |

## Settled already

- Publish interval is 10 s, so expect roughly 26,000 rows a day across three nodes
- Relational database, 7-day retention on raw readings, `occupancy_profile` is never deleted
- Schema is in `DESIGN.md` 6.2 — start from it rather than inventing one

## Open and blocking

- **Push or pull** (decision D-1). This design assumes nodes publish to Mosquitto. Mosquitto cannot be
  polled, so if the group picks pull, the firmware and this repo both change shape.
- **Fontys VM or GNS3, or both** (decision D-2) — yours to answer.
