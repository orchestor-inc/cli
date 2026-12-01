# Orchestor CLI: ターミナルから AI 動画と画像を生成する

[![Latest release](https://img.shields.io/github/v/release/orchestor-inc/cli?label=release)](https://github.com/orchestor-inc/cli/releases/latest)
[![License](https://img.shields.io/github/license/orchestor-inc/cli)](LICENSE)

`orc` は [Orchestor](https://www.orchestor.io) のコマンドラインツールです。テキストからの動画生成（text-to-video）、画像からの動画生成（image-to-video）、AI 画像生成、音声合成（text-to-speech）を、ターミナル、スクリプト、コーディングエージェントから実行できます。Seedance 2.5、Veo 3.1、Kling 4、MAGI-2、GPT Image 2、Nano Banana 2.1 などのモデルを 1 つの CLI で使えます。

```sh
orc image generate --model gpt-image-2 --prompt "A red cube on a white background" --wait
```

このリポジトリは CLI のリリース、インストールスクリプト、Issue を管理します。CLI のソースは別の場所で管理しています。[English README](README.md)

## インストール

### macOS と Linux

```sh
curl -fsSL https://orchestor.io/install | sh
orc --version
```

Node.js は不要です。Alpine Linux では先に `libstdc++` を入れてください。

```sh
apk add --no-cache libstdc++
```

### Windows

[Releases](https://github.com/orchestor-inc/cli/releases/latest) からアーキテクチャに合うアーカイブをダウンロードし、`orc.exe` を展開して PowerShell から実行します。

```powershell
.\orc.exe --version
```

## クイックスタート

```sh
orc init                      # ログイン、Workspace の選択、コーディングエージェントの接続
orc image models list         # モデルを選ぶ
orc image generate --model gpt-image-2 --prompt "A red cube on a white background" --wait
```

スクリプトや CI では、シークレット管理から `ORCHESTOR_API_KEY` を設定し、`orc init --workspace <id> --non-interactive` を実行します。

## AI 動画を生成する（text-to-video、image-to-video）

プロンプトから動画を生成し、URL だけを出力します。

```sh
orc video generate --model seedance-2.5 --prompt "Slowly moving along a coast at dawn" \
  --wait --timeout 10m --field result.video_url --raw
```

静止画を最初のフレームとして渡し、動画にします。

```sh
orc video generate --model veo-3.1 --prompt "Slow push-in" \
  --image-url https://example.com/start.png --wait --timeout 10m
```

動画モデルは `orc video models list` で確認できます。

## 画像を生成する

```sh
orc image models list
orc image generate --model nano-banana-2.1 --prompt "A product photo of a ceramic mug" --wait
```

`--dry-run` を付けると、リクエストを送らずに内容だけを表示します。クレジットは消費しません。

## 音声を合成する（text-to-speech）

```sh
printf '%s\n' '{"model":"qwen-audio-3.0-tts","transcript":"Hello.","voice":{"id":"Ono_Anna"}}' \
  | orc tts generate --stdin --wait --field result.audio_url --raw
```

声の一覧は `orc tts voices list` で確認できます。

## Claude Code、Codex、Cursor から使う（MCP サーバーとエージェントスキル）

`orc init --skills --mcp` は、見つかったコーディングエージェントに Orchestor Skills を入れ、ホスト型の MCP サーバーを設定します。エージェントからの実行は自動で検出し、プロンプトを出しません。機械向けの出力には `--json` を付けます。`orc agent-help --json` で全コマンドと引数を一覧できます。

CLI を使わずにエージェントを接続する場合は、ホスト型の [MCP サーバー](https://www.orchestor.io/docs/mcp) か [Orchestor プラグイン](https://github.com/orchestor-inc/orchestor-plugin) を使います。

## CI とスクリプトで使う

シークレット管理から `ORCHESTOR_API_KEY` を設定し、プロンプトなしで Workspace を選びます。

```sh
orc init --workspace <id> --non-interactive --no-skills --no-mcp
```

ジョブをバックグラウンドで始め、あとで確認します。

```sh
orc image generate --model gpt-image-2 --prompt "A red cube" --json   # job.id を返す
orc jobs status <job-id>
orc jobs result <job-id>
```

どのコマンドも `--json`、`--field`、`--raw`、`--non-interactive`、`--help` を受け付けます。失敗したコマンドは 0 以外で終了し、`--json` のときはエラーに `reason`、`request_id`、次に実行するコマンドが入ります。詳しくは[エラーと終了コード](https://www.orchestor.io/docs/cli/errors)を参照してください。

## 更新

macOS と Linux のインストーラーで入れた場合は、次を実行します。

```sh
orc update
```

Windows で手動でダウンロードした場合は、最新リリースの実行ファイルに置き換えてください。

## リリースファイル

各リリースには macOS（Apple silicon と Intel）、Linux（x64 と arm64、glibc と musl）、Windows（x64 と arm64）の binary と、`install.sh`、`checksums.txt` が含まれます。

展開する前に、`checksums.txt` の SHA-256 でアーカイブを検証してください。macOS の binary は ad-hoc 署名で、公証は受けていません。Windows の binary は署名していません。

## ドキュメントとサポート

- [CLI のドキュメント](https://www.orchestor.io/docs/cli)
- [AI エージェント向けドキュメント（llms.txt）](https://www.orchestor.io/llms.txt)
- [リリースノート](https://github.com/orchestor-inc/cli/releases)
- [バグを報告する](https://github.com/orchestor-inc/cli/issues/new?template=bug_report.yml)
- [脆弱性を報告する](SECURITY.md)

## ライセンス

[LICENSE](LICENSE) を参照してください。
