<div align="center">

<h1>CTP for Scoop</h1>

**Install CTP on Windows with Scoop.**

[Website](https://uniqueoss.com) · [Issues](https://github.com/uniqueopensource/scoopctp/issues)

[![GitHub stars](https://img.shields.io/github/stars/uniqueopensource/scoopctp?logo=github&label=stars&color=F5B301)](https://github.com/uniqueopensource/scoopctp/stargazers)
[![License](https://img.shields.io/badge/license-MIT%20or%20Apache%202.0-2EA44F)](LICENSE-MIT)

</div>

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

<!-- CONTRIBUTORS:START -->
<h2>Contributors <a href="https://github.com/uniqueopensource/scoopctp/graphs/contributors"><img src="https://raw.githubusercontent.com/uniqueopensource/scoopctp/main/.github/contributors/count.svg" alt="2" height="20" align="top"/></a></h2>
<p>
  <a href="https://github.com/claude" title="claude"><img src="https://raw.githubusercontent.com/uniqueopensource/scoopctp/main/.github/contributors/claude.svg" width="40" height="40" alt="claude"/></a>
  <a href="https://github.com/KPhanindraReddy" title="KPhanindraReddy"><img src="https://raw.githubusercontent.com/uniqueopensource/scoopctp/main/.github/contributors/kphanindrareddy.svg" width="40" height="40" alt="KPhanindraReddy"/></a>
</p>
<!-- CONTRIBUTORS:END -->
