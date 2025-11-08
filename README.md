# wsl2-podman-setup

Windows 11 上で WSL2 + Podman を使い、Cursor（VSCode互換AIエディタ）などの開発用途に最小手順で開発環境を整えるためのスクリプトとドキュメントです。GPU は不要、Docker Desktop 不要、rootless Podman 前提です。

- 最小・再実行可能・DryRun 対応の PowerShell スクリプト
- WSL2 有効化 → Ubuntu 導入 → systemd 有効化 → Podman/podman-compose 導入 → シム作成 → スモークテスト
- Windows から `docker` / `docker-compose` / `podman` を実行すると WSL 内の Podman が動作するシムを同梱

## 使い方（クイックスタート）

1) 管理者 PowerShell でドライラン

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\wsl-podman-setup.ps1 -DryRun
```

2) 本実行（初回は Ubuntu 導入 → 初期ユーザー作成 → 再実行が必要）

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\wsl-podman-setup.ps1
# 初期ユーザー作成後
powershell -NoProfile -ExecutionPolicy Bypass -File .\wsl-podman-setup.ps1 -SkipWSLInstall
```

3) 新しい PowerShell で確認

```powershell
podman --version
podman run --rm hello-world
# シム（内部は Podman 実行）
docker --version
docker ps
```

## ドキュメント

- docs/qiita-wsl-cursor-podman-setup.md

## ライセンス

特に指定がなければ、必要に応じて後日追加してください（現状は未設定）。
