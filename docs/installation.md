# Installation and usage

## Installation

The runtime and the plugins are not on npm yet. Build a package from each GitHub release and install both in the project that runs your backend. This example adds the Slack plugin:

```bash
git clone --depth 1 --branch v0.2.2 https://github.com/escalated-dev/escalated-plugin-runtime.git
(cd escalated-plugin-runtime && npm install && npm run build && npm pack --pack-destination ..)

git clone --depth 1 --branch v0.2.0 https://github.com/escalated-dev/escalated-plugin-slack.git
(cd escalated-plugin-slack && npm install && npm run build && npm pack --pack-destination ..)

npm install ./escalated-dev-plugin-runtime-0.2.2.tgz ./escalated-dev-plugin-slack-0.2.0.tgz
```

Keep the two `.tgz` files: `package.json` refers to them. The cloned folders can be deleted.

This package is installed alongside any SDK plugins you want to use. The host framework's bridge spawns it automatically — you do not need to run it manually.

## Usage

The runtime is started by the framework bridge (e.g., `escalated-laravel`, `escalated-rails`, `escalated-django`). You typically do not invoke it directly. The bridge spawns it as:

```bash
node node_modules/@escalated-dev/plugin-runtime/build/bin/escalated-plugins.js
```
