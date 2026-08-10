# dev-hook-inspector (Official mirror)

Installable releases of the **Dev Hook Inspector** mod for [gen1recomp](https://github.com/bryanthaboi/gen1recomp).

**What it does**: once installed, the START menu gains a HOOKS entry
listing every installed mod's public surface: the exports other mods
can call through `mod.find(id)` and the events they broadcast, each
with a description pulled from the mod's own source. Every pick is
also printed to the console, untruncated and copyable.

**Why**: gen1recomp mods integrate through exports and events, but
nothing in the game shows what a given mod actually offers; wiring
mods together means reading their source. The inspector answers that
in-game, against what is really installed and running, and needs no
cooperation from the inspected mods: exports are enumerated live off
the loader, events and descriptions are read from each mod's own code.
Built for mod authors; regular players don't need it.

Grab the newest `.zip` from [Releases](https://github.com/shanehudson-gen1recomp-mods/dev-hook-inspector/releases) and install it in-game: **MODS > Import mod .zip**. Installed copies get update checks through the launcher automatically.

Source code and issues live in the [mods monorepo](https://github.com/shanehudson-gen1recomp-mods/monorepo); this repo only hosts releases.


## All mods in this family

- [Double Battles](https://github.com/shanehudson-gen1recomp-mods/double_battles) (`double_battles`): Wild and trainer double battles: 1v2, 2v2 and trainer pairs, in classic, wide and 3D.
- [Free Fly](https://github.com/shanehudson-gen1recomp-mods/free_fly) (`free_fly`): A party member that knows FLY can take off and free-roam over the overworld, then land anywhere walkable.
- [Wild Skies](https://github.com/shanehudson-gen1recomp-mods/wild_skies) (`wild_skies`): Ambient flying Pokémon from the local encounter table roam the sky in loose flocks, resting on streets and rooftops.
- **Dev Hook Inspector** (`dev-hook-inspector`, this repo): Developer tool: a HOOKS entry on the START menu lists every installed mod's public exports, engine-hook wraps and events.