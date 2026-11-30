# This repository is no longer maintained!

NeverIdle is now included in [nixpkgs](https://github.com/NixOS/nixpkgs/blob/nixos-unstable/pkgs/by-name/ne/never-idle/package.nix).

# NeverIdle-Nix

Nix packaging for [NeverIdle](https://github.com/layou233/NeverIdle) — periodically waste CPU, memory and network resources to keep servers alive.

## Adding as a flake input

```nix
{
  inputs = {
    never-idle.url = "github:yueyinqiu/NeverIdleNix";
  };
}
```

## Package

The binary is exposed as `NeverIdle`:

```nix
never-idle.packages.${system}.never-idle
```

Or try it directly from the CLI:

```console
$ nix shell github:yueyinqiu/NeverIdleNix
```

---

All documentation and `description` fields in this repository are AI-generated.
