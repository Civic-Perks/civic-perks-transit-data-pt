# Civic Perks — Portuguese transport data

Public GTFS schedule datasets for Portugal, downloaded from the operator open-data sources listed by
API Aberta and published as-is so the Civic Perks transport map can read lines, stops and
destinations without asking a live API for each view.

- Source catalogue: [API Aberta GTFS docs](https://apiaberta.pt/docs/endpoints#gtfs)
- API Aberta connector source: [apiaberta/connector-gtfs](https://github.com/apiaberta/connector-gtfs)
- Published: 2026-12-15T17:51:44.433Z
- Layout: `feeds/<feed_id>.zip` (raw GTFS zip), `apiaberta/gtfs-feeds.json` and
  `apiaberta/gtfs-meta.json` (API Aberta metadata snapshots), `index.json` (bytes, SHA-256,
  license and source for every file), `NOTICE.md` (attribution and licenses).

| Feed | File | License | Bytes | Source |
| --- | --- | --- | ---: | --- |
| Carris Metropolitana | `feeds/undefined.zip` | see operator | 62,450,544 | [source](https://api.carrismetropolitana.pt/v2/gtfs) |
| Metropolitano de Lisboa | `feeds/undefined.zip` | CC-BY | 659,817 | [source](https://metrolisboa.pt/google_transit/googleTransit.zip) |
| CP — Comboios de Portugal | `feeds/undefined.zip` | NAP-PT | 339,515 | [source](https://publico.cp.pt/gtfs/gtfs.zip) |
| Fertagus | `feeds/undefined.zip` | see operator | 87,670 | [source](https://www.fertagus.pt/GTFSTMLzip/Fertagus_GTFS.zip) |
| Metro do Porto | `feeds/undefined.zip` | see operator | 332,920 | [source](https://dadosabertos.cm-porto.pt/dataset/713a680c-9e19-11f1-84ed-6abdb6d5cf34/resource/ed724df6-2dda-467c-a6d5-cb027426d82c/download/horarios_gtfs_mdp_07_09_2026.zip) |
| STCP | `feeds/undefined.zip` | cc-zero | 9,379,064 | [source](https://dadosabertos.cm-porto.pt/dataset/71490e40-9e19-11f1-84ed-6abdb6d5cf34/resource/94ad1662-e033-4ccf-b63c-8806f124c3dc/download/gtfs_feed.zip) |

## Refresh

From the Civic Perks code repository, with a token in `github/token.txt`:

```
node scripts/transit-data-publish.mjs
```

The script downloads each current feed, verifies the zip signature, writes the checksums and pushes
one commit to this repository. No account, position, token or personal data is published.
