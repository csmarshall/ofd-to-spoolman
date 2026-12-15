# 0009. Merge policy: OFD's published catalog wins on overlap, SpoolmanDB fills the gaps

- Status: Proposed
- Date: 2026-11-12 (supersedes [ADR 0004](0004-merge-policy-spoolmandb-wins.md))

## Context

[ADR 0004](0004-merge-policy-spoolmandb-wins.md) made SpoolmanDB win on duplicates and rejected "OFD wins" for two reasons: it would change entries users may already have linked, and the roadmap preferred fixing OFD data upstream over overriding it. Two things have changed since.

First, OFD now publishes its own Spoolman catalog. The exporter proposed in [ADR 0007](0007-upstream-spoolman-exporter-to-ofd.md) was merged upstream on 2026-11-06 (OFD PR #878) and `https://api.openfilamentdatabase.org/spoolman/filaments.json` and `materials.json` are served by OFD's nightly build (checked 2026-11-11: both return 200; 24,173 filament records). This converter therefore no longer needs its own copy of the OFD-to-Spoolman mapping, and keeping two copies lets them drift: on 2026-11-11 the home-server and Pages catalogs differed from OFD's own on temperatures (about 5,800 field differences on shared ids, because this converter averages the recommended range while OFD's exporter uses the generic slicer setting first, as the OFD maintainer asked in review) and on 834 colour fields.

Second, the upstream-first route from ADR 0004 happened. The vendor audit ([ADR 0008](0008-vendor-data-audit-conventions.md)) corrected OFD values from first-party sources in more than a hundred merged upstream PRs, so where the two catalogs disagree, OFD's side now has recorded evidence. I have not re-measured the conflict report since, so I cannot say how many of its 1,761 entries are now resolved.

The same overlap still exists: of 9,534 SpoolmanDB entries in the Pages catalog on 2026-11-11, 1,985 match an OFD record exactly on manufacturer, material, name, weight and diameter (after normalisation) and 3,204 match on manufacturer, material and name; about 6,330 have no OFD counterpart by that key. The differences in brand spelling make some of the unmatched ones look more absent than they are.

## Decision

The published catalog is OFD's own `spoolman/filaments.json` and `materials.json`, taken as published, plus every SpoolmanDB filament whose dedupe key `(manufacturer, material, name, weight, diameter)` does not appear in OFD's catalog. Where a key is in both, OFD's record wins. SpoolmanDB materials not in OFD's materials file are kept.

The converter stops reading OFD's `all.json` and drops its own mapping and name-shortening code for OFD entries; names and colours are whatever OFD's exporter produced. Brand spelling is still unified across the two sources, first seen first, and OFD is now seen first.

Guards change accordingly: the SpoolmanDB superset guard (exit 5) is relaxed to "every SpoolmanDB filament that OFD does not cover is present and unchanged, and every SpoolmanDB entry that OFD does cover is accounted for by an OFD record with the same dedupe key"; the shrink guards stay.

## Consequences

Good: one mapping, maintained upstream, so temperatures, names and colours in the home-server catalog stop drifting from OFD's; the audit corrections reach every Spoolman instance through this catalog, not only through OFD's; discontinued products stay in the catalog, matching OFD's choice.

Bad: with OFD's spelling seen first, brand spellings of SpoolmanDB-only entries change case or punctuation where the two sources spell a brand differently (on 2026-11-13 live data, 13 brands and about 2,600 entries, for example Extrudr becomes extrudr and Formfutura becomes FormFutura); this is cosmetic and was accepted. The merged materials file does not list every material that filaments reference (512 SpoolmanDB-only filaments on 2026-11-13); I read Spoolman's `externaldb.py` only and did not test a live Spoolman, so whether that matters is not verified. A Spoolman filament created from a SpoolmanDB id that OFD also covers loses its catalog entry, because that id is no longer in the catalog. The filament and its spools keep working; only the link to the catalog entry dangles. In the one instance I checked, 6 of 8 SpoolmanDB-linked filaments were in that position; I have not measured it elsewhere. Spoolman has no alias mechanism for ids, and I have not tested whether it re-resolves such links. The superset guard no longer protects "nothing SpoolmanDB offered ever disappears", only "nothing that OFD does not replace disappears". Dedupe is still exact-key, so a differently named product appears twice ([#3](https://github.com/csmarshall/ofd-to-spoolman/issues/3)). The converter now depends on OFD's catalog being up and well-formed, so the OFD side of the shrink and freshness guards needs checking against the new input.

## Alternatives considered

- Keep SpoolmanDB winning and only port OFD's temperature rule to the OFD-only entries. Rejected for now: it keeps two mapping copies and hides audited OFD values for the overlapping entries; it remains the fallback if the dangling-link cost proves too high.
- Point Spoolman at OFD's catalog alone. Rejected for now: it would drop roughly 6,330 SpoolmanDB-only entries; a request for Spoolman to accept more than one external database was filed as [Donkie/Spoolman#1327](https://github.com/Donkie/Spoolman/issues/1327).
- Field-by-field merge. Rejected for the reason in ADR 0004: it creates records that match neither source.

## References

- [ADR 0004](0004-merge-policy-spoolmandb-wins.md), [ADR 0007](0007-upstream-spoolman-exporter-to-ofd.md), [ADR 0008](0008-vendor-data-audit-conventions.md)
- OFD PR #878 (exporter, merged 2026-11-06), OFD PR #885 (identical-name note)
- [Donkie/Spoolman#1327](https://github.com/Donkie/Spoolman/issues/1327)
