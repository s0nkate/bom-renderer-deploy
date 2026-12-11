# Windows x86_64 — v2026.12.12.1

Private candidate: **PENDING_WINDOWS_RUNTIME_VALIDATION**. [Release / downloads](https://github.com/s0nkate/bom-renderer-deploy/releases/tag/v2026.12.12.1).
Hướng dẫn tiếng Việt: [README-WINDOWS.md](README-WINDOWS.md).
Sign into GitHub with repository access and download `BomRenderer-Windows-x86_64.zip`.
GitHub source-code ZIP / Linux ZIP are not Windows builds. Private assets require authenticated access.

Archive SHA256: `41a3ff46c42753954fc0b193a1966fa87faf52d1175dea55eccfda7c4bc7ed5c`. Reused Windows ABI2 native DLL SHA256: `05871225e4cbbd0243df971865b45bb4eaea6c4685eee70386b3586b2feb1642`.

## Install and start

Use Windows x64 with a working interactive desktop, graphics driver and audio output endpoint. Rendering uses
Direct3D11 on the adapter Unity/Windows selects. H264 encoding uses **OpenH264 SOFTWARE**; Windows NVENC is not
compiled into this DLL. A GPU-rendered window does not prove hardware encoding.

Open PowerShell in the download directory:

```powershell
if ((Get-FileHash -LiteralPath .BomRenderer-Windows-x86_64.zip -Algorithm SHA256).Hash.ToLowerInvariant() -ne '41a3ff46c42753954fc0b193a1966fa87faf52d1175dea55eccfda7c4bc7ed5c') { throw 'SHA256 mismatch' }
Expand-Archive -LiteralPath .BomRenderer-Windows-x86_64.zip -DestinationPath 'C:BOMRendererv2026.12.12.1'
cd 'C:BOMRendererv2026.12.12.1'
.Start-Renderer.cmd
```

The launcher creates `renderer.env` from the example and prompts for the backend renderer token without echo.
Use a stable unique `BOM_RENDERER_ID`, default `win1`. Linux `gpu1` and Windows `win1` may run together; never assign
the same ID. For an update, stop the old launcher first and copy its private `renderer.env`/local JSON to the new
folder under the same Windows user. Do not put credentials into Git, commands, release ZIPs or chat.

Always keep the complete executable, `BomRenderer_Data`, `UnityPlayer.dll`, Mono runtime and native DLL together.
Use `Start-Renderer.cmd`, not the executable alone. It loads the Windows policy and protects the private config.
The game audio mix is captured without a physical microphone, but Windows needs an active physical/virtual audio
output device and Windows Audio service. Keep the desktop session logged in; do not use Session 0 or `-nographics`.

## Status / restart / logs

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .Check-Status.ps1
Get-Content .logsPlayer.log -Tail 100 -Wait
powershell -NoProfile -ExecutionPolicy Bypass -File .Stop-Renderer.ps1
.Start-Renderer.cmd
```

The launcher detaches the renderer, so closing the launch terminal does not intentionally stop it. For automatic
startup, first configure/test credentials manually, then optionally add an **At logon** Task Scheduler action
pointing to the full `Start-Renderer.cmd`, working directory the same version folder, **Run only when user is logged
on**, no credential/token arguments. Do not log off; test behavior after RDP disconnect/minimize on the target host.

## Acceptance and rollback

Three H264 targets remain 1920x1080/60/6500 kbps, 1280x720/60/2500 and 854x480/60/1000 under congestion control.
OpenH264 CPU capacity can reduce delivered FPS. Check three real RID dimensions/counters and FE decoded frames/audio.
Verify upright video, HP trail/hit feedback, multi-hit/healing, backend-confirmed KO and consecutive matches.
If FE still has an old Windows-only image-flip workaround, remove it; the capture stage now corrects D3D orientation.

Local build/compiled checks and offline D3D11 startup passed. Live room publishing, target audio/video and combat FPS
remain pending. No Linux VM was restarted or modified. Rollback: stop this version, return to the previous complete
Windows folder with the same private config/ID, then start its launcher. Never replace the DLL while running.
