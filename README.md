# stend

This repository contains a list of subscription sources for the Stend program—the locations from which it retrieves server addresses.

Previously, this list was hardcoded into the application. Whenever a source became unavailable or a new one was added, a new version of the program had to be built and distributed. Now, the program automatically downloads `sources.txt` from this location and uses it, provided it is more recent than the version embedded within the application.

## How the program verifies the list

The final line of the file contains an Ed25519 signature for the preceding content. The corresponding public key is embedded in the program; the private key is not present here. The program will reject any list with an invalid signature, regardless of where it was downloaded from. It will also ignore any list that is older than the one it already possesses.

Consequently, this repository serves merely as a storage location. If an unauthorized party were to upload a file here, it would have no effect, as they lack the necessary private key.

## Where the program downloads it from

- `raw.githubusercontent.com/dadanobel/stend/main/sources.txt`
- `cdn.jsdelivr.net/gh/dadanobel/stend@main/sources.txt`

The program queries both addresses simultaneously and selects the most recent, verified response. If GitHub is inaccessible, the program will retry via its internal tunnel once that tunnel becomes operational. If all attempts fail, the program falls back to the most recently saved list or the one embedded in the application.

## Format

```
stend-sources 1 <date in UTC>
<level> <w or -> <subscription address> [mirror ...]
...
sig <signature>
```

- Level 1 — verified sources from Russia; the program attempts these first. Level 2 — a large, general list. Level 3 — a backup list. The levels are processed in order.
- `w` — a source compiled for operator whitelists. This only affects the labels shown in the program’s log.
- Mirrors — alternative addresses for the same file. These are only tried if the primary address fails to respond.
- Lines starting with `#` — comments.
