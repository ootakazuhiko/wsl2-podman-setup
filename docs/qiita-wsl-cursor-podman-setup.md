# Windows 11 上で WSL2 + Podman を使い、Cursor（VSCode互換AIエディタ）の開発環境を最小手順で構築する

本記事では、Windows 11 上で WSL2 + Podman を用い、Cursor（VSCode 互換の AI エディタ）でのアプリ開発を支えるための最小構成の開発環境を構築します。LLM を自前で動かすのではなく、AI 支援（補完/自動化）を快適に使うための基盤整備にフォーカスします。GPU は不要です。

- WSL2 有効化、Ubuntu 導入（初回のみ、再実行が必要）
- systemd 有効化（/etc/wsl.conf）
- rootless Podman + podman-compose 導入と基本設定
- Windows から `docker`/`podman` を叩けるシム（薄いラッパー）作成
- `hello-world` によるスモークテスト（任意）

---

## TL;DR（最小手順）

1) 以下のスクリプトを `wsl-podman-setup.ps1` として保存します（管理者 PowerShell で実行するため）。

2) ドライラン（副作用なしの事前確認）

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\wsl-podman-setup.ps1 -DryRun
```

3) 実行（初回: Ubuntu 未導入であれば導入 → Linux ユーザー作成 → 再実行が必要）

```powershell
# 初回（Ubuntu 未導入の場合は自動導入。導入後は -SkipWSLInstall で再実行）
powershell -NoProfile -ExecutionPolicy Bypass -File .\wsl-podman-setup.ps1

# 初期ユーザー作成を終えたら再実行
powershell -NoProfile -ExecutionPolicy Bypass -File .\wsl-podman-setup.ps1 -SkipWSLInstall
```

4) 新しい PowerShell を開いて確認（PATH 反映のため）

```powershell
podman --version
podman run --rm hello-world
# 互換シム（内部は Podman 実行）
docker --version
docker ps
```

---

## スクリプト（wsl-podman-setup.ps1）

「最小・再実行可能・読みやすさ・信頼性」を重視しています。DryRun モードを備え、手順確認ができます。Windows 側に `docker`/`docker-compose`/`podman` のシムを作成し、Cursor 等が `docker` を要求する場合でも Podman で動作します。

```powershell
#requires -Version 5.1
<#
Windows 11 + WSL2 + Ubuntu に rootless Podman を導入して
Cursor（VSCode互換AIエディタ）などの開発環境で使える基盤を最小手順で整備します。
- WSL 有効化 / 既定バージョン 2
- Ubuntu ディストリ確認/導入（初回は再実行が必要）
- WSL 内 systemd 有効化（/etc/wsl.conf）
- Podman / podman-compose / 必要コンポーネント導入
- rootless 設定（subuid/subgid, fuse-overlayfs, registries）
- ユーザー systemd の podman.socket 有効化（Docker API 互換）
- Windows 側に docker / podman シムを作成
- hello-world でスモークテスト（任意）

DryRun モードでは副作用を発生させず、実施予定の手順のみを表示します。
#>

[CmdletBinding()]
param(
    [string]$DistroName = "Ubuntu",
    [switch]$SkipWSLInstall,
    [switch]$NoDockerShim,   # docker シムを作らない
    [switch]$NoTest,         # スモークテストしない
    [switch]$DryRun          # 変更なしで手順だけを実行
)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

# ----- Logging helpers -----
function Step   ($m){ Write-Host "==> $m" -ForegroundColor Cyan }
function Info   ($m){ Write-Host "    $m" -ForegroundColor Gray }
function Warn   ($m){ Write-Warning $m }
function Ok     ($m){ Write-Host "✓ $m" -ForegroundColor Green }

# ----- Admin (elevation) -----
function Ensure-Admin {
  if ($DryRun) { Info "DryRun: 管理者昇格はスキップします"; return }
  $p = New-Object Security.Principal.WindowsPrincipal([Security.Principal.WindowsIdentity]::GetCurrent())
  if (-not $p.IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)) {
     Write-Host "管理者で再実行します..." -ForegroundColor Yellow
     $args = @()
     if ($PSBoundParameters.ContainsKey('DistroName')) { $args += "-DistroName `"$DistroName`"" }
     if ($SkipWSLInstall){ $args += "-SkipWSLInstall" }
     if ($NoDockerShim){ $args += "-NoDockerShim" }
     if ($NoTest){ $args += "-NoTest" }
     if ($DryRun){ $args += "-DryRun" }
     Start-Process powershell -Verb RunAs -ArgumentList ("-NoProfile -ExecutionPolicy Bypass -File `"$PSCommandPath`" " + ($args -join " "))
     exit
  }
}

# ----- Utilities -----
function Invoke-WSLScript {
  param([string]$Script, [string]$Title)
  if ($DryRun) { Step "WSL[$DistroName] (DryRun): $Title"; return }
  Step "WSL[$DistroName]: $Title"
  & wsl.exe -d $DistroName -- bash -lc $Script
}

function Write-TextFile {
  param([string]$Path, [string]$Content, [string]$Encoding = "ASCII")
  if ($DryRun) { Info "DryRun: ファイル作成/上書き $Path"; return }
  $dir = Split-Path -Parent $Path
  if ($dir -and -not (Test-Path $dir)) { New-Item -ItemType Directory -Path $dir | Out-Null }
  Set-Content -Path $Path -Value $Content -Encoding $Encoding -Force
}

# ----- Steps -----
function Enable-WSL {
  Step "WSL / VM Platform 機能の有効化と WSL2 既定化"
  if ($DryRun) {
    Info "DryRun: Enable-WindowsOptionalFeature をスキップ"
    Info "DryRun: wsl --set-default-version 2 をスキップ"
    return
  }
  foreach ($f in @("Microsoft-Windows-Subsystem-Linux","VirtualMachinePlatform")) {
    $s = (Get-WindowsOptionalFeature -Online -FeatureName $f).State
    if ($s -ne 'Enabled') { Enable-WindowsOptionalFeature -Online -FeatureName $f -NoRestart | Out-Null }
  }
  try { & wsl.exe --set-default-version 2 | Out-Null } catch {}
}

function Ensure-Distro {
  Step "ディストリ '$DistroName' の存在確認 / 導入"
  if ($DryRun) { Info "DryRun: wsl -l -q / wsl --install は実行しません"; return }
  if (-not (Get-Command wsl.exe -ErrorAction SilentlyContinue)) {
    throw "wsl.exe が見つかりません。Windows の『Windows Subsystem for Linux』を有効化してください。"
  }
  $list = (& wsl.exe -l -q) -split "`r?`n" | Where-Object { $_ } | ForEach-Object Trim
  if ($list -contains $DistroName) { Ok "ディストリは導入済み"; return }
  if ($SkipWSLInstall) { throw "ディストリ '$DistroName' が未導入です。-SkipWSLInstall を外して再実行してください。" }
  Write-Host "Ubuntu を導入します。別ウィンドウで初期ユーザー作成を完了後、このスクリプトを -SkipWSLInstall で再実行してください。" -ForegroundColor Yellow
  & wsl.exe --install -d $DistroName
  exit
}

function Enable-Systemd {
  $cmd = @'
set -e
sudo mkdir -p /etc
if [ ! -f /etc/wsl.conf ] || ! grep -q 'systemd' /etc/wsl.conf ; then
  sudo tee /etc/wsl.conf >/dev/null <<'CONF'
# Generated by wsl-podman-setup.ps1
[boot]
systemd=true
[automount]
enabled=true
mountFsTab=true
options = "metadata,umask=22,fmask=11"
CONF
else
  # sed の \s は環境差があるため ERE を明示
  sudo sed -E -i 's/^[[:space:]]*systemd[[:space:]]*=.*/systemd=true/' /etc/wsl.conf || true
fi
'@
  Invoke-WSLScript -Script $cmd -Title "systemd を有効化 (/etc/wsl.conf)"
  if ($DryRun) {
    Info "DryRun: wsl --shutdown は実行しません"
  } else {
    Info "WSL をシャットダウンして設定を反映します"
    & wsl.exe --shutdown
  }
}

function Install-Podman {
  $cmd = @'
set -e
if [ -x /usr/bin/apt-get ]; then
  sudo apt-get update -y
  sudo apt-get install -y podman uidmap slirp4netns fuse-overlayfs podman-compose netavark aardvark-dns
else
  echo "Unsupported distro base" >&2; exit 2
fi

# rootless 用 subuid/subgid を確保
user="$USER"
if ! grep -q "^$user:" /etc/subuid 2>/dev/null; then echo "$user:100000:65536" | sudo tee -a /etc/subuid >/dev/null; fi
if ! grep -q "^$user:" /etc/subgid 2>/dev/null; then echo "$user:100000:65536" | sudo tee -a /etc/subgid >/dev/null; fi

# rootless storage 設定（fuse-overlayfs）
mkdir -p ~/.config/containers
if ! [ -f ~/.config/containers/storage.conf ]; then
  cat > ~/.config/containers/storage.conf <<'STOR'
[storage]
driver = "overlay"
RUNROOT = "/run/user/1000/containers"
GRAPHROOT = "$HOME/.local/share/containers/storage"
[storage.options]
mount_program = "/usr/bin/fuse-overlayfs"
STOR
fi

# 既定レジストリ
sudo mkdir -p /etc/containers/registries.conf.d
sudo tee /etc/containers/registries.conf.d/999-default.conf >/dev/null <<'REG'
unqualified-search-registries = ["docker.io","ghcr.io","quay.io"]
REG

# ユーザー systemd で Docker 互換ソケットを有効化
if command -v systemctl >/dev/null 2>&1 && [ "$(ps -p 1 -o comm=)" = "systemd" ]; then
  sudo loginctl enable-linger "$USER" || true
  systemctl --user enable --now podman.socket || true
fi

podman --version || true
podman-compose --version || true
'@
  Invoke-WSLScript -Script $cmd -Title "Podman / 付随ツールをインストール"
}

function Create-Shims {
  Step "Windows 側の docker/podman シム作成"
  $bin = Join-Path $env:USERPROFILE "bin"
  if ($DryRun) {
    Info "DryRun: $bin にシム (podman.cmd, docker*.cmd) を作成予定"
  } else {
    if (-not (Test-Path $bin)) { New-Item -ItemType Directory -Path $bin | Out-Null }
  }

  $podmanCmd = @"
@echo off
setlocal
wsl.exe -d $DistroName -- podman %*
"@
  Write-TextFile -Path (Join-Path $bin "podman.cmd") -Content $podmanCmd

  if (-not $NoDockerShim) {
    $dockerCmd = @"
@echo off
setlocal
if /i "%1"=="compose" (
  shift
  wsl.exe -d $DistroName -- podman-compose %*
) else (
  wsl.exe -d $DistroName -- podman %*
)
"@
    $dockerComposeCmd = @"
@echo off
setlocal
wsl.exe -d $DistroName -- podman-compose %*
"@
    Write-TextFile -Path (Join-Path $bin "docker.cmd") -Content $dockerCmd
    Write-TextFile -Path (Join-Path $bin "docker-compose.cmd") -Content $dockerComposeCmd
  }

  if (-not $DryRun) {
    $pathUser = [Environment]::GetEnvironmentVariable("Path","User")
    if (-not (($pathUser -split ";") -contains $bin)) {
      [Environment]::SetEnvironmentVariable("Path", "$pathUser;$bin","User")
      Write-Host "PATH に $bin を追加しました。新しい PowerShell を開き直してください。" -ForegroundColor Yellow
    }
  } else {
    Info "DryRun: PATH 追記はスキップ"
  }
}

function Test-Podman {
  if ($NoTest) { Info "スモークテストはスキップされました (-NoTest)"; return }
  if ($DryRun) { Step "DryRun: スモークテストをスキップ (hello-world)"; return }
  $cmd = @'
set -e
podman info --format "cgroups={{.Host.CgroupVersion}} networkBackend={{.Host.NetworkBackend}}" || true
podman run --rm hello-world || podman run --rm docker.io/library/hello-world
'@
  Invoke-WSLScript -Script $cmd -Title "hello-world でスモークテスト"
}

# ----- Main flow -----
try {
  Ensure-Admin
  Enable-WSL
  Ensure-Distro
  Enable-Systemd
  Install-Podman
  Create-Shims
  Test-Podman
  Ok "セットアップ完了。新しい PowerShell で 'podman' または 'docker' が利用できます。"
  Info "WSL へ入る: wsl -d $DistroName"
  Info "コンテナ操作: podman ps / podman-compose up"
  Info "Docker API: unix://`$XDG_RUNTIME_DIR/podman/podman.sock (WSL 内)"
}
catch {
  Write-Error $_
  exit 1
}
```

---

## シムとは（本記事の文脈）

- 「薄いラッパー」のことです。Windows から `docker` / `docker-compose` / `podman` を実行すると、WSL 内の Ubuntu にコマンドを中継して実行します。
- これにより、Cursor や各種ツールが `docker` を呼ぶケースでも、裏側で Podman を使って問題なく操作できます。
- 生成されるファイル例（ユーザーのホーム配下）
  - `%USERPROFILE%\bin\docker.cmd`
  - `%USERPROFILE%\bin\docker-compose.cmd`
  - `%USERPROFILE%\bin\podman.cmd`

---

## ドライラン / 構文チェック

- 構文チェック（パースのみ）

```powershell
powershell -NoProfile -Command "$t=$null;$e=$null;$src=Get-Content -Raw .\wsl-podman-setup.ps1; [System.Management.Automation.Language.Parser]::ParseInput($src,[ref]$t,[ref]$e)|Out-Null; if($e){$e|%{ $_.Extent.StartLineNumber.ToString()+': '+$_.Message}; exit 1} else {'OK: PowerShell syntax valid'}"
```

- ドライラン（副作用ゼロ）

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\wsl-podman-setup.ps1 -DryRun
```

---

## よくある質問 / トラブルシューティング

- Q. `wsl.exe` が見つかりません
  - A. 「Windows の機能の有効化」で「Windows Subsystem for Linux」「仮想マシンプラットフォーム」を有効にしてください。スクリプトが自動で有効化を試みますが、OS の再起動が必要な場合があります。
- Q. `systemd` が動いていないと言われる
  - A. `/etc/wsl.conf` の `[boot] systemd=true` を確認し、`wsl --shutdown` で反映してください。WSL 内で `ps -p 1 -o comm=` が `systemd` を返すことを確認します。
- Q. `docker` コマンドはどこで動いていますか？
  - A. Windows 側で実行した `docker` は、作成されたシムにより WSL 内の Podman を呼び出します。Docker Desktop は不要です。
- Q. ボリュームマウントのパス指定は？
  - A. Linux 形式で指定します（例: `-v /mnt/c/Users/<あなた>/project:/work`）。Windows 形式 `C:\...` は自動変換されません。

---

## おわりに

本記事のスクリプトは「最小・再実行可能・読みやすさ・信頼性」を重視しています。Cursor 等の AI 支援を活かしつつ、Docker Desktop なしで軽量なコンテナ開発環境を整えたい場合に有効です。ニーズに合わせて `-NoDockerShim` や `-NoTest` のオプションを活用してください。

必要に応じて、Compose のサンプルやエージェント環境の雛形も追補可能です。
