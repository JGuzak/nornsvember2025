# Nornsvember 2025

![Gear](./images/setup.JPG)

[YouTube playlist of Nornsvember 2025 jams](http://www.youtube.com/watch?v=GbLVYwP9gBw&list=PL3KEdS0LgHvB-8IWUhqQ0eJTxCKZGd23k)

## Requirements

* Norns
  * [MLRE](https://github.com/sonocircuit/mlre) by Sonocircuit
* Grid (One or Zero)
* 16nx (Optional, can be subsituted for other encoder/fader MIDI controllers)

## Installing

Copy the following contents from this repo onto Norns;

| Source Path | Destination Path |
| - | - |
| `\mlre\sessions\{pset}` | `~\dust\data\mlre\sessions\` |
| `\mlre\mlre-0{x}.pset` | `~\dust\data\mlre\` |

Alternatively, you can install all psets by copying `\mlre\{script}\` into `\dust\data\mlre\` on norns. Just be sure to backup any existing psets you already have first.

You can add these psets around your existing `mlre` psets by modifying the number in the `.pset` file and associated `session` data folder to be unique from other psets on your norns.
