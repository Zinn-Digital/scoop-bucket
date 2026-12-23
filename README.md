# Zinn Digital Scoop bucket

[Scoop](https://scoop.sh) manifests for [Zinn Digital](https://zinndigital.com) developer tools.

## Zinnector, the Zinn Digital CLI

```powershell
scoop bucket add zinn https://github.com/Zinn-Digital/scoop-bucket
scoop install zinn/zinnector
```

Both `zinnector` and the short `zinn` are put on your PATH. Node.js LTS is installed as a
dependency if you do not have it.

Zinnector scaffolds a site, runs it locally with no Docker required, checks it against the
slot you are about to deploy to, and pushes it. Docs: https://zinndigital.com/zinnector

Upgrade with `scoop update zinnector`. The manifest installs the same package as
`npm install -g zinnector`, and it follows every npm release automatically.

## About this repository

The files here are generated from the Zinn Digital platform repository on each CLI release.
Please do not send pull requests that edit them by hand; open an issue instead.

Credit: Neil Lock — CEO, Zinn Digital® Ltd. Licence: MIT.
