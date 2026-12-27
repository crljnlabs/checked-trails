# Extra ways

Paths and tracks that official maps show and [OpenStreetMap](https://www.openstreetmap.org) does not have yet,
ready to add to a route planner or a map. Made for the route planner of [actlete](https://crljnlabs.com).

- **`sources.json`** and **[ATTRIBUTION.md](ATTRIBUTION.md)**: for every country the source, its edition, its
  licence and the credit it asks for.
- **The ways** are in the [latest release](https://github.com/crljnlabs/extra-ways/releases/latest):

| File                    | What it is                                                                     |
| ----------------------- | ------------------------------------------------------------------------------ |
| `<country>.geojson.gz`  | the ways of a country, with heights where the source has them                  |
| `extra-ways.versatiles` | the same as vector tiles (layer `extra_ways`, zoom 12 to 14), credits included |
| `brouter.tar.gz`        | one list per data file of BRouter                                              |
| `sources.json`          | the sources, with the number and length of the ways                            |
| `SHA256SUMS`            | checksums of all files                                                         |

The addresses never change, for example
`https://github.com/crljnlabs/extra-ways/releases/latest/download/ch.geojson.gz`.

## What is in the list

A way is in it only when all of this holds:

- No way of OpenStreetMap lies near it, not even a closed, planned or removed one.
- It is a path or a small road, and the official map knows no traffic restriction for it.
- Both ends lead to an open way that both maps have, directly or over other extra ways.
- It does not run between houses or along one, nor over the grounds of a business, allotments, a camp site, a golf
  course, a railway, an airfield or the army.
- It is nowhere steeper than 40 % (over 50 m), where the source has heights.

**Every way was looked at.** An AI model saw each one on the newest official aerial image and on the shaded relief of
the bare ground, which shows ways under trees too. A way is in the list when it is clearly there from end to end. When
it is only probably there, a second, stronger model had to agree. A way that stops halfway, is only the edge of a
field or a ditch, or cannot be told is not in the list.

| Where                                                                                                                    | Missing in OpenStreetMap | In the list |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------ | ----------- |
| Switzerland and Liechtenstein                                                                                            | 13,669                   | 7,648       |
| France: Haut-Rhin, Bas-Rhin, Vosges, Doubs, Territoire de Belfort, Jura, Haute-Saône, Meurthe-et-Moselle, Meuse, Moselle | 74,950                   | 27,680      |
| Germany: North Rhine-Westphalia                                                                                          | 20,640                   | 8,981       |
| Germany: Hesse                                                                                                           | 53,020                   | 18,227      |
| Belgium: Flanders                                                                                                        | 9,407                    | 1,291       |

To check the check, the stronger model looked again at 210 pieces of accepted ways in each country (630 in France) without
knowing what the first look had said. It agreed on 92 to 97 of 100.

**`certainty` says how clear a way is:** `clear`, or `probable` when both looks only found it probably there. 18,752 of
the ways are `probable`, and in the second check about one in ten of them was not found again (of the others, one in
forty). Show them differently on a map: they may be gone.

**What it does not tell you:** An official map says that a way exists, not that everybody may use it, and nobody
went there to look. A gate, a private yard or an overgrown path can be in it. A way that OpenStreetMap has as
closed is never in the list.

`bicycle=dismount` marks unpaved ways steeper than 20 %. It is our advice for route planners, not a sign on the
way.

## Licence

The list is an [Open Database License 1.0](LICENSE) database: use it for anything, name the sources
([ATTRIBUTION.md](ATTRIBUTION.md)), and offer a changed list under the same licence. It holds data of official
maps, whose own licences are in the same file, and was made by comparing them with OpenStreetMap.

## The map under it

The ways are drawn on a map that has credits of its own. For the map of actlete's route planner they are:

| Part                 | Source                                                   | Licence   | Credit                                    |
| -------------------- | -------------------------------------------------------- | --------- | ----------------------------------------- |
| Map data and routing | [OpenStreetMap](https://www.openstreetmap.org/copyright) | ODbL 1.0  | © OpenStreetMap contributors (required)   |
| Land cover           | [ESA WorldCover 2021](https://esa-worldcover.org)        | CC BY 4.0 | ESA WorldCover 2021 (CC BY 4.0, required) |
| Map styles           | [VersaTiles](https://versatiles.org)                     | CC0       | none                                      |
| Letters on the map   | Noto Sans                                                | OFL 1.1   | none on the map                           |

## Mistakes

A way that is not there, or must not be used: please open an issue with its `id` or its place. If you were there
yourself, the best place for a missing way is OpenStreetMap. It then leaves this list with the next release.
