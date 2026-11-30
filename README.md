# A³ Mixer UI

The virtual desk of [A³ Mixer](https://github.com/a3-audio/a3-mixer), the DJ
mixer of [A³ Audio](https://github.com/a3-audio/a3-system): the hardware desk's
layout on a screen, for a second operator or as a stand-in for the hardware. It
sends what the hardware sends and shows what A³ Core reports over OSC. JUCE 9 /
C++17, no audio; it is a3-mixer's submodule `a3-mixer-ui` and ships as the Debian
package `a3-desk`.

![Four StemDecks around the A³ desk and A³ Motion, each deck playing its own track](https://a3-audio.github.io/img/a3-setup.jpg)

**Documentation: https://a3-audio.github.io/a3-doc/**

- [OSC reference](https://a3-audio.github.io/a3-doc/ressources/osc.html).
  Addresses, ports and hosts come from a3-core's `a3-osc.json`.

## Install from the A³ apt archive

The package `a3-desk` installs the virtual desk (`a3-desk --fullscreen`). Add the signed archive once (suite `forky`: Debian testing, amd64; `trixie`: Debian 13 or Raspberry Pi OS, arm64), then install:

```sh
SUITE=forky   # or trixie
wget -qO- https://a3-audio.github.io/a3-system/KEY.gpg | sudo gpg --dearmor -o /usr/share/keyrings/a3-audio.gpg
sudo tee /etc/apt/sources.list.d/a3-audio.sources >/dev/null <<EOF
Types: deb
URIs: https://a3-audio.github.io/a3-system
Suites: $SUITE
Components: main
Signed-By: /usr/share/keyrings/a3-audio.gpg
EOF
sudo apt update && sudo apt install a3-desk
```

More: [installing A³](https://a3-audio.github.io/a3-doc/configuration/install.html).

## Build and test

JUCE 9.0.3 installed to `~/local/juce`, plus GoogleTest and `xvfb-run` for
the tests:

```bash
./test.sh                  # configure, build, run the suite on a screen of its own
./test.sh -- -R LedScale   # only some tests
```

The tests read an offline copy of the OSC truth: `$A3_OSC_TRUTH`, else
a3-core beside this checkout (`../../a3-core`, as in the a3-system umbrella),
else `/usr/share/a3/a3-osc.json`.

`tests/fixtures/desk-cases.json` is a copy of the fixture a3-mixer's Python
desk generates (`software/tests/fixtures/make_desk_cases.py`); a3-mixer's
tests hold the two equal. Change it there, then copy it here.

## Package

`packaging/stage` is the recipe a3-system's `installer/package.py` builds the
`a3-desk` package from:

```bash
python3 ../../installer/package.py . --out ~/a3-debs
```

## Licence

Code GPL-3.0-or-later, this README CC-BY-SA-4.0, trivial files CC0-1.0 — see
`.reuse/dep5` and `LICENSES/` ([REUSE](https://reuse.software/)).
