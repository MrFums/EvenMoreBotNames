# Changelog

## 1.1.0 for SPT 5.0

- Ported to SPT 5.0. SPT 5.0 keeps PMC names in `pmc.json` instead of the USEC and BEAR bot files, so the names now go there. No change for players.

## 1.1.0

- `UsecNamesToLoad` and `BearNamesToLoad` now load the same names on every start instead of a new random set. Mods that make a profile per name, like PBT, no longer redo it on every start.
- Raising either number keeps the names you already had and adds more.
- New `NameSeed` option. Change it to pick a different set of names.

## 1.0.0

First release.
