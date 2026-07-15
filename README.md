# JFRK Codex Plugins

Public Codex plugin catalog for packages maintained by JFRK. Plugin source is
downloaded from npm; product repositories can remain private.

Pony users can configure this catalog and install the matching plugin version
through the ChatGPT desktop app without installing the optional Codex CLI:

```fish
npm install --global @jfrk/pony
pony setup chatgpt
```

Restart ChatGPT, then open **Plugins > Personal** and install Pony. Users who
have installed the separate Codex CLI can instead use:

```fish
codex plugin marketplace add jfrk/codex-plugins
codex plugin add pony@jfrk
```
