# Merouane CC POC Marketplace

This fork is a development marketplace for a controlled Codex-to-Claude proof of
concept. It is not the canonical Sendbird marketplace and is not intended for
production use.

The bundled `cc` snapshot was copied from
[`MerouaneBen/cc-plugin-codex`](https://github.com/MerouaneBen/cc-plugin-codex)
at immutable source commit:

```text
5471e35c3f3097462203c6a55098024ebd63765e
```

Current plugins:

- `cc` — Claude Code Plugin for Codex

Add this marketplace branch with:

```bash
codex plugin marketplace add MerouaneBen/codex-marketplace --ref feat/background-job-lifecycle
codex plugin add cc@merouane-cc-poc
```

After marketplace install, run:

```text
$cc:setup
```

The plugin still owns global hook setup and repair. Run the POC only in the
disposable test repository; do not use this development snapshot for DocFlow.
