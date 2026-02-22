# ADSR_V2 – Controls

## Build Quickstart (fresh clone on macOS)
```sh
git clone --branch BAKER_START https://github.com/meandthetrio/BAKER.git /tmp/BAKER_friendcheck
cd /tmp/BAKER_friendcheck
git submodule update --init --recursive
make clean && make -j4 all
```

If you already cloned the repo, run `git submodule update --init --recursive` once before building.

## Simple (no SHIFT)
- Pod Button 1: (unused)
- Pod Button 2: (unused)
- Pod Encoder Click: Toggle saturation on/off
- Pod Encoder Rotate: Adjust saturation drive
- External Encoder Click: Toggle delay on/off
- External Encoder Rotate: Adjust delay mix

## With SHIFT
- SHIFT + Button 1: TestPing (event-queue test)
- SHIFT + Button 2: All Notes Off (panic)
- SHIFT + Pod Encoder Click: Hold‑10 test (push 10 notes + 11th to force one steal)
- SHIFT + Pod Encoder Rotate: Adjust master level
- SHIFT + External Encoder Click: Toggle loop mode (FWD ↔ PINGPONG)
- SHIFT + External Encoder Rotate: Adjust LPF cutoff
