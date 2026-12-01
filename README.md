# Orchestor CLI: AI video and image generation from your terminal

[![Latest release](https://img.shields.io/github/v/release/orchestor-inc/cli?label=release)](https://github.com/orchestor-inc/cli/releases/latest)
[![License](https://img.shields.io/github/license/orchestor-inc/cli)](LICENSE)

`orc` is the command-line interface for [Orchestor](https://www.orchestor.io). Use it for text-to-video, image-to-video, AI image generation, and text-to-speech from a terminal, a script, or a coding agent. One CLI reaches models such as Seedance 2.5, Veo 3.1, Kling 4, MAGI-2, GPT Image 2, and Nano Banana 2.1.

```sh
orc image generate --model gpt-image-2 --prompt "A red cube on a white background" --wait
```

This repository holds CLI releases, the install script, and the issue tracker. The CLI source is maintained separately. [日本語の README](README.ja.md)

## Install

### macOS and Linux

```sh
curl -fsSL https://orchestor.io/install | sh
orc --version
```

Node.js is not required. On Alpine Linux, install `libstdc++` first:

```sh
apk add --no-cache libstdc++
```

### Windows

Download the archive for your architecture from [Releases](https://github.com/orchestor-inc/cli/releases/latest), extract `orc.exe`, and run it from PowerShell:

```powershell
.\orc.exe --version
```

## Quick start

```sh
orc init                      # log in, pick a Workspace, connect your coding agents
orc estimate gpt-image-2 --input '{"prompt":"A red cube on a white background"}'   # cost, no charge
orc image generate --model gpt-image-2 --prompt "A red cube on a white background" --wait
```

For scripts and CI, set `ORCHESTOR_API_KEY` from your CI secrets and run `orc init --workspace <id> --non-interactive`.

## Generate AI video (text-to-video, image-to-video)

Generate a video from a prompt and print only its URL:

```sh
orc video generate --model seedance-2.5 --prompt "Slowly moving along a coast at dawn" \
  --wait --timeout 10m --field result.video_url --raw
```

Animate a still image by passing it as the first frame:

```sh
orc video generate --model veo-3.1 --prompt "Slow push-in" \
  --image-url https://example.com/start.png --wait --timeout 10m
```

List video models with `orc video models list`.

## Generate images

```sh
orc image models list
orc image generate --model nano-banana-2.1 --prompt "A product photo of a ceramic mug" --wait
```

Add `--dry-run` to print the request without sending it or spending credits.

## Text to speech

```sh
printf '%s\n' '{"model":"qwen-audio-3.0-tts","transcript":"Hello.","voice":{"id":"Ono_Anna"}}' \
  | orc tts generate --stdin --wait --field result.audio_url --raw
```

Find voices with `orc tts voices list`.

## Use it from Claude Code, Codex, or Cursor (MCP server and agent skills)

`orc init --skills --mcp` installs Orchestor Skills and configures the hosted MCP server for the coding agents it finds. Agents are detected and never prompted. Pass `--json` for machine-readable output, and run `orc agent-help --json` to list every command with its arguments.

To connect an agent without the CLI, use the hosted [MCP server](https://www.orchestor.io/docs/en/mcp) or install the [Orchestor plugin](https://github.com/orchestor-inc/orchestor-plugin).

## Use it in CI and scripts

Set `ORCHESTOR_API_KEY` from your CI secrets, then select a Workspace without prompts:

```sh
orc init --workspace <id> --non-interactive --no-skills --no-mcp
```

Start a job in the background and check on it later:

```sh
orc image generate --model gpt-image-2 --prompt "A red cube" --json   # returns job.id
orc jobs status <job-id>
orc jobs result <job-id>
```

Every command accepts `--json`, `--field`, `--raw`, `--non-interactive`, and `--help`. Failed commands exit non-zero, and with `--json` the error includes a `reason`, a `request_id`, and the next command to run. See [errors and exit codes](https://www.orchestor.io/docs/en/cli/errors).

## Update

For installations made with the macOS and Linux installer:

```sh
orc update
```

For a manually downloaded Windows executable, replace it with the executable from the latest release.

## Release files

Each release contains binaries for macOS (Apple silicon and Intel), Linux (x64 and arm64, glibc and musl), and Windows (x64 and arm64), plus `install.sh` and `checksums.txt`.

Verify an archive against the SHA-256 digest in `checksums.txt` before extracting it. macOS binaries have ad-hoc signatures and are not notarized. Windows binaries are unsigned.

## Documentation and support

- [CLI documentation](https://www.orchestor.io/docs/en/cli)
- [Docs for AI agents (llms.txt)](https://www.orchestor.io/llms.txt)
- [Release notes](https://github.com/orchestor-inc/cli/releases)
- [Report a bug](https://github.com/orchestor-inc/cli/issues/new?template=bug_report.yml)
- [Report a security vulnerability](SECURITY.md)

## License

See [LICENSE](LICENSE).
