# Subnet calculator and VLSM planner

**Try the tool:** https://valentin-auger-laboratoire.github.io/portfolio/outils/sous-reseaux/

## What the tool does
IPv4 addressing web tool, in plain HTML / CSS / JavaScript (no library, no server).

**"VLSM planner" tab**: enter a network (e.g. `172.16.0.0/24`) and the list of subnets with their host count. The tool:
- sorts the needs from largest to smallest and gives each one the **smallest possible block**, **aligned** on its size and **with no overlap**;
- shows the full plan: network, mask, gateway (first address), usable range, broadcast, usable and wasted addresses;
- shows the share of the network still free and the next available block;
- exports the plan as **CSV** (`;` separator, opens in Excel).

Option: point-to-point links as **/31** (RFC 3021) for 2-host needs.

**"Analyse an address" tab**: for an address with a prefix (e.g. `172.16.10.37/26`): network, mask, wildcard, broadcast, first and last address, host count, class, private or public, and a **binary view** (network bits / host bits).

## Files
| File | Purpose |
|---|---|
| `vlsm.js` | Calculation engine (no browser dependency, testable with Node) |
| `index.html` | User interface, French / English |
| `tests/test.js` | Engine tests |

## Run the tests
```bash
node tests/test.js
```
Fixed cases (textbook /24, Paris site of the [teleradiology network PoC](https://github.com/Valentin-Auger-Laboratoire/poc-reseau-teleradiologie)) and **3,000 random splits**: every block is aligned, inside the base network, large enough for its need, and none overlaps another.

## Use locally
Open `index.html` in a browser. Nothing is sent over the Internet.
