# CTP Scoop bucket

Official UniqueOSS Scoop bucket for [CTP](https://github.com/uniqueopensource/CTP) (Context Transport Protocol) on Windows (x64). This is an independent bucket, not part of Scoop Main or Extras.

## Install on Windows

```powershell
scoop bucket add ctp https://github.com/uniqueopensource/scoopctp.git
scoop install ctp/ctp
ctp --version
```

Uninstall with:

```powershell
scoop uninstall ctp
```

## Release details

- Source release: [CTP v0.1.0](https://github.com/uniqueopensource/CTP/releases/tag/v0.1.0)
- Archive: `ctp-0.1.0-x86_64-pc-windows-msvc.zip` (`ctp.exe` at archive root)
- SHA-256: `757325b7e6b8c3b656ff120d0efadffb1c0f910c6ea02b4e8bd184c994806cfa` (verified against `v0.1.0` `SHA256SUMS`)
- Docs / playground: [uniqueopensource.github.io/CTP](https://uniqueopensource.github.io/CTP/)

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).
