# Memory view (UI plugin)

Shows the active workspace's `PERSONA.md` in **Settings > Packages > Configuration**.

## Install

Register the plugin in `~/.sakana/config.toml`:

```toml
[runtime.ui_plugins]
plugins = [
  { manifest = "/absolute/path/to/plugins/memory_view/manifest.toml", enabled = true },
]
```

Open **Settings > Packages > Configuration**. If the Memory card does not appear, reopen Settings or restart Sakana Code.

## Scope

- Reads the active workspace's `PERSONA.md` (the project profile).
- Read-only. Use `/persona`, `/remember`, and `/forget` to edit it.
- The global `~/.sakana/persona.md` is not shown in this version.
