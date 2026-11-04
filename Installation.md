# Installation

## macOS

Requires macOS 12+ and Xcode Command Line Tools (Swift 5.9+).

```bash
git clone https://github.com/olcayalkan/NotDefteri.git
cd NotDefteri
./scripts/kisayol-kur.sh
not
```

## Linux (Ubuntu 22.04)

```bash
git clone https://github.com/olcayalkan/NotDefteri.git ~/NotDefteri
~/NotDefteri/scripts/linux-kur.sh
```

## `not` command

| Command | Action |
|---|---|
| `not` | Build if needed, open |
| `not -r` | Release build |
| `not -t` | Test, open if passing |
| `not -d` | Clean build |

## Update

```bash
git pull && not
```
