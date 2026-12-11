# Linux x86_64 — v2026.12.12.1

Private candidate: **PENDING_VM_VALIDATION**. [Release / downloads](https://github.com/s0nkate/bom-renderer-deploy/releases/tag/v2026.12.12.1).
Hướng dẫn tiếng Việt: [DEPLOY-AUTO.md](../DEPLOY-AUTO.md).
Download `BomRenderer-Linux-x86_64.zip`, not GitHub's source-code ZIP.

Archive SHA256: `3a2814e4687244741fc150f21b1ff34f235c53daac17eaefbb0c8fc21e4418fb`. Native ABI2 is reused; no native build is required on the VPS.
Ubuntu 22.04/24.04 x86_64, glibc >= 2.35. Driver/display/NVENC access must be supplied by the GPU host.

## One-line PuTTY deployment

Create a fine-grained GitHub PAT restricted to **bom-renderer-deploy only**, Contents Read-only and automatic
Metadata Read-only. The command prompts without echo; never insert the PAT or backend credential into a command.
Log into the VPS and paste this complete single line. It pins bootstrap and archive SHA256.
The installer asks separately for the backend renderer token when needed.

```bash
$( [ "$(id -u)" = 0 ] || printf sudo ) bash -c 'set +x; set +a; set -euo pipefail; umask 077; if ! command -v curl >/dev/null; then s=$SECONDS; while lslocks -n -o PATH | grep -Eq "^/var/(lib/dpkg/|lib/apt/lists/|cache/apt/archives/)"; do ((SECONDS-s<900)) || exit 1; sleep 2; done; [[ -z "$(dpkg --audit)" ]] || exit 1; apt-get -o DPkg::Lock::Timeout=900 update; p=$(apt-get -s install --no-install-recommends curl); ! grep -Eq "^(Inst|Remv|Conf) (nvidia-|libnvidia-|cuda-drivers|linux-(image|headers|modules|kvm|generic))" <<< "$p" || exit 1; apt-get -o DPkg::Lock::Timeout=900 install -y --no-install-recommends curl; fi; d=$(mktemp -d /tmp/bom-private.XXXXXXXX); trap '"'"'unset tok; rm -f -- "$d/bootstrap.sh"; rmdir -- "$d"'"'"' EXIT; IFS= read -r -s -p "GitHub fine-grained PAT (deploy repo only, Contents read): " tok </dev/tty; printf "\n" >/dev/tty; [[ "$tok" =~ ^github_pat_[A-Za-z0-9_]{20,501}$ ]] || exit 1; c=$(curl -q -fsS --proto "=https" --tlsv1.2 --header @/dev/fd/4 -o "$d/bootstrap.sh" -w "%{http_code}" "https://api.github.com/repos/s0nkate/bom-renderer-deploy/contents/bootstrap.sh?ref=42ef211572e5fab760127f7f370893703a96fc57" 4< <(printf "Authorization: Bearer %s\nAccept: application/vnd.github.raw+json\nX-GitHub-Api-Version: 2026-03-10\n" "$tok")); [[ "$c" == 200 ]] || exit 1; printf "%s  %s\n" "05e1a8eeb22ba1487b0ab733f7a201ca45c901c5b58ea0a788177781c977383b" "$d/bootstrap.sh" | sha256sum -c -; exec 3< <(printf "%s" "$tok"); unset tok; bash "$d/bootstrap.sh" --token-fd 3 --repository "s0nkate/bom-renderer-deploy" --version "v2026.12.12.1" --archive-sha256 "3a2814e4687244741fc150f21b1ff34f235c53daac17eaefbb0c8fc21e4418fb" --root "/workspace/bom-renderer" --renderer-id gpu1; exec 3<&-'
```

This sets stable renderer ID `gpu1`. Use the `putty-gpu2.txt` asset for a second host; never reuse an ID while both
run. Existing IDs and credentials are preserved during redeployment. Installation automatically downloads,
verifies, selects GPU/CPU, prepares dependencies/X11/XAUTHORITY/audio, checks FFI, installs supervision and starts.
APT locks are waited on safely; do not kill dpkg/unattended-upgrades or delete lock files.

## GPU / CPU behavior

- AUTO with exposed compatible NVIDIA uses GPU rendering and **H264 NVENC_REQUIRED**. A broken exposed GPU/NVENC
  fails visibly; it does not silently switch encoding to CPU.
- No NVIDIA: explicit saved CPU mode uses Mesa llvmpipe/Xvfb and OpenH264. CPU-only 1080p60 is a target, not a guarantee.
- `SDL_IM_MODULE=none XMODIFIERS=@im=none` is retained. No Dedicated Server, `-nographics` or `-nosound`.
- Target layers: 1920x1080/60/6500 kbps, 1280x720/60/2500, 854x480/60/1000, subject to congestion control/capacity.
- Room `bom-arena-live`, tracks `battle-camera` and `battle-audio`; renderer IDs control unique participant identities.
- Systemd survives SSH disconnect/reboot on supported hosts. Containers require the provider startup hook for reboot recovery.

## Status / restart / logs

```bash
sudo bash /workspace/bom-renderer/check-status.sh --wait 120
sudo bash /workspace/bom-renderer/restart-game.sh
sudo tail -F /workspace/bom-renderer/logs/Player.log
python3 /workspace/bom-renderer/Tools/BomRenderer/collect-vfx-performance.py --renderer-dir /workspace/bom-renderer --seconds 60 --out /tmp/bom-60s
```

Check HP/trail, multi-hit, healing, both KO winners, next match, audio and orientation on FE. GPU acceptance requires
actual NVIDIA H264 encoder stats/hardwareEncoding=true and three different RID dimensions/counters, not merely ABI
or session probe success. Compare render/capture/FFI/encode/FE FPS during combat. Do not claim 60 FPS from targets.

## Rollback

The transactional installer preserves the previous release and rolls back failed activation. For a later regression,
stop the managed renderer and run the previous release's pinned command with the same ID. Do not overwrite a running
folder, mix native libraries or delete shared private configuration. No production VM was changed during packaging.
