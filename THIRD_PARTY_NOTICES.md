# Third-party notices

Deskora is independent and is not affiliated with or endorsed by RustDesk, AnyDesk or TeamViewer. Comparison names do not grant rights to their trademarks or proprietary code.

| Component | Source / version | License handling |
| --- | --- | --- |
| RustDesk client | https://github.com/rustdesk/rustdesk/tree/1.5.3 · `95cca3f661f635b3cc85c04935fe8d96d8f432ef` | AGPL-3.0; original `LICENCE`, authors and file notices retained |
| hbb_common | https://github.com/rustdesk/hbb_common/tree/fae47e024dd83cef6aaecde0aa7d11731df11649 | Included at the upstream client's exact Git submodule pin; original notices retained |
| RustDesk Server OSS | https://github.com/rustdesk/rustdesk-server/tree/1.1.16 · `73523b31cfd25d77dee862e6fc9f5e1fb5e485ef` | AGPL-3.0; original license and authors retained; Pro source/features not imported |
| React / React DOM | Locked by `apps/console/package-lock.json` | MIT; installed package license retained |
| Laravel framework | Locked by `apps/api/composer.lock` | MIT; installed package license retained |
| Qt for Python / PySide6-Essentials | [6.12.1](https://pypi.org/project/PySide6-Essentials/6.12.1/) in `apps/connect/requirements.txt` | Qt/PySide LGPL/GPL terms apply; review installed package and Qt component notices before redistribution. External dependency; not bundled in this source import |
| AnyDesk / TeamViewer / Windows RDP / OpenSSH | Independently installed clients invoked by `apps/connect` | Their own license and usage terms apply; no client executable is bundled and invoking a client does not grant redistribution rights |
| Flutter / Dart | External build SDK, not a Deskora-owned engine | Their own SDK notices apply; a local SDK is not redistributed by the source release |
| Native codecs, Rust crates and Flutter plugins | RustDesk Cargo/pubspec manifests and locks | Mixed licenses; review transitive and system-linked components before binary distribution |
| PostgreSQL / Redis / proxy/container images | `infra/images.lock.json` | Image-specific licenses apply; digest pinning is not a license clearance |

The complete AGPL text is in `LICENSE` and in upstream trees. Dependency versions are controlled by the committed locks. Production web bundles retain installed dependency license texts; their notices are also exported alongside the release package.

Deskora Connect 0.3 was supplied by the user and imported into `apps/connect`; its archive provenance is recorded in `apps/connect/INTEGRATION.md`. This integration does not alter the licenses, notices or binaries of the separately shipping Deskora native distribution.

Do not remove this file or upstream legal notices during white label builds. Rebranding UI display text does not relicense an upstream work. The initial dependency inventory is not a complete binary distribution compliance audit.
