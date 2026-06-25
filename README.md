# RaidKits

Reworks the default loadouts on the character screen's **Standard** tab and adds a stack of new ones, so the kits you can buy in one click are actually worth running.

The stock starter kits pull cheap gear off the traders, which is why they're easy to buy — but they ship with filler ammo that bounces off anything with armour. RaidKits keeps the trader-friendly idea and builds on it: the twelve vanilla kits get rebranded and rebuilt around the best budget round their weapon can chamber, and another twenty kits are added on top — twelve kitted meta loadouts and eight cheaper competitive ones.

It's a **server mod** — a single DLL plus a data file, no client plugin and no profile edits. It rewrites the default equipment presets in memory when the server starts.

## What you get

**Twelve reworked kits** — same gear, same price, better ammo. Each one is renamed and reloaded with a trader-grade penetrator in its own calibre (buckshot becomes flechette, 9x18 P becomes PBM, 5.45 SP becomes BP, and so on).

**Twelve meta kits** — fully built weapons with optics, class 5 body armour and a helmet, loaded with top-tier ammo: M4A1, HK 416, AK-74N, AK-103, AK-12, RD-704, SR-25, RSASS, SCAR-H, MCX, VSS and SVDS.

**Eight competitive-budget kits** — cheaper weapons with strong ammo and lighter class 4 armour: ADAR, SKS, AKM, AKS-74, MP-153, Saiga-9, VPO-209 and a scoped Mosin.

Every kit is still buyable. When you buy one the game sources each piece from the traders and, for anything traders don't stock, the flea market (flea needs to be unlocked at PMC level 15). The reworked and budget kits lean on trader gear; the meta kits will pull their better ammo and armour from the flea.

## Install

1. Drop the `RaidKits` folder into `<SPT>\user\mods\`.
2. Restart the server. The console shows `RaidKits loaded` with a count of what changed.
3. If the game was already open, restart the client so it picks up the new kit list.

Requires **SPT 4.0.x**.

## Config

`config.json`:

| Key | Default | What it does |
|---|---|---|
| `Enabled` | `true` | Master switch. `false` leaves the standard kits alone. |
| `RenameKits` | `true` | Apply the RaidKit names to the twelve vanilla kits. |
| `UpgradeAmmo` | `true` | Swap the vanilla kits' loaded ammo for the budget round. |
| `AddExtraKits` | `true` | Add the twenty new kits. |
