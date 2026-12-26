# Zinn Digital Scoop bucket

[Scoop](https://scoop.sh) manifests for [Zinn Digital](https://zinndigital.com) developer tools.

## Install

```powershell
scoop bucket add zinn https://github.com/Zinn-Digital/scoop-bucket
scoop install zinn/zinnector
```

Node.js LTS is installed as a dependency if you do not have it. Upgrade with
`scoop update zinnector`. The manifest installs the same package as
`npm install -g zinnector`, and it follows every npm release automatically.

It puts two commands on your PATH: `zinn` for apps and `zinnector` for WordPress sites.

## `zinn`: put an app live with Zinn® Deploy

```sh
zinn deploy   # build and release the app in this folder
zinn dev      # run it locally with the live app's environment variables
```

What every Zinn® Deploy app gets:

- **Deploy before you sign up.** Run `zinn deploy` and get a live address with no account. It stays
  up for 24 hours; claim it with a free account to keep it.
- **Keys pasted into code are stopped.** Before every build Zinn® Deploy looks for API keys and
  private keys, and if it finds one the build stops before anything is deployed. The build log
  names the file and line, never the key.
- **Fake, lookalike and vulnerable packages caught.** Every package your app depends on is checked
  after each build.
- **Fix it automatically.** When a build fails or your app stops, the app's page reads the logs and
  tells you the cause and the steps to fix it, also as JSON that your editor's AI can apply through
  the Zinn® MCP server.
- **Deploy on every push** to GitHub, a preview app for every pull request, and one-click rollback.

More: https://zinndigital.com/container-hosting

## `zinnector`: build WordPress sites

Zinnector scaffolds a site, runs it locally with no Docker required, checks it against the
slot you are about to deploy to, and pushes it. Docs: https://zinndigital.com/zinnector

## About this repository

The files here are generated from the Zinn Digital platform repository on each CLI release.
Please do not send pull requests that edit them by hand; open an issue instead.

Credit: Neil Lock — CEO, Zinn Digital® Ltd. Licence: MIT.
