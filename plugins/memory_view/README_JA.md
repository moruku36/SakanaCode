# Memory view（UI プラグイン）

**設定 > パッケージ > 構成** に、現在のワークスペースの `PERSONA.md` を表示します。

## インストール

`~/.sakana/config.toml` に登録します:

```toml
[runtime.ui_plugins]
plugins = [
  { manifest = "/absolute/path/to/plugins/memory_view/manifest.toml", enabled = true },
]
```

**設定 > パッケージ > 構成** を開きます。Memory カードが表示されない場合は、設定を開き直すか、Sakana Code を再起動してください。

## 表示範囲

- 現在のワークスペースの `PERSONA.md`（プロジェクトプロファイル）を読み取ります。
- 読み取り専用です。編集は `/persona`・`/remember`・`/forget` を使います。
- グローバルの `~/.sakana/persona.md` はこの版では表示しません。
