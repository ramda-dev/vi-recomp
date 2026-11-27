## VI-Recomp

VI-Recomp is a compatibility layer: it runs an Xbox Series title natively on Windows. The title's x86-64 code runs
unchanged inside our process, and VI-Recomp supplies the console platform underneath it: the loader, the runtime
services, a Direct3D 12 back end and a shader recompiler that turns the console's GPU code into DXIL on first use.
See [docs/architecture.md](docs/architecture.md).

This is a fork of [the upstream project](https://github.com/ProjectLeonidaL/leonida). This README doesn't name the
title; [the upstream README](https://github.com/ProjectLeonidaL/leonida#readme) describes what it targets and how to
run it.

## Compliance

This repository contains no game files, keys or executables, and nothing made from them; the upstream
[asset policy](docs/asset-policy.md) applies here too. You need your own copy of the game, obtained legally. This fork
doesn't discuss how to obtain or extract it.

## Contact

Questions about the project go to [the upstream project](https://github.com/ProjectLeonidaL/leonida#contact).

## Credits

This fork stands on the work of:

- **[The upstream project](https://github.com/ProjectLeonidaL/leonida)**, continued by
  [orkan1k](https://github.com/orkan1k), and
  [its contributors](https://github.com/ProjectLeonidaL/leonida/graphs/contributors).
- **[fxceless's fork of VIctory](https://github.com/fxceless/victory-gta6)**, which the upstream project continues with
  its history kept.
- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and its contributors, the base of everything here:
  the loader, the runtime services, the Direct3D 12 back end and the shader recompiler.
- **[XCL](https://github.com/ivall/xcl)** by ivall and its contributors (GPL-2.0-only), used as a reference; fixes
  inspired by it were written anew.
- **myokex**, **Spexivus**, **joroyt**, **tightfall** and **Joshua Odom**, for the fixes described in the upstream
  README's [credits](https://github.com/ProjectLeonidaL/leonida#credits).

The changes in fxceless's fork were developed with [Claude Code](https://claude.com/claude-code), and so are this
fork's own changes.

The game and all related names are trademarks of their owners. This project is not affiliated with or endorsed by
them.

## License

GPL-3.0-or-later, like the upstream project, fxceless's fork and VIctory. See [LICENSE](LICENSE).
