# skills-gpu

Skill bersama untuk memilih GPU cloud (RunPod Community/Secure) dengan **biaya per hasil serendah mungkin**. Dipakai banyak agen AI: YT-Motion (3D Blender, 3D WebGL, suara) dan agen lain.

## Isi

- `gpu-termurah/SKILL.md`: aturan umum (memilih GPU, menyaring host, render, laporan biaya).
- `gpu-termurah/jalur/`: satu berkas per kebutuhan render (`blender-cycles`, `webgl-chrome`, `suara-tts`, dan `_contoh-jalur-baru.md` untuk jalur baru).

## Pasang

Claude Code (semua project di komputer ini):

```powershell
git clone https://github.com/febriarifdwilaksono/skills-gpu D:\Plugin\skills-gpu
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\gpu-termurah" -Target "D:\Plugin\skills-gpu\gpu-termurah"
```

Agen lain (Codex, dll.): arahkan ke `gpu-termurah/SKILL.md` atau baca `AGENTS.md`.

## Update

```powershell
git -C D:\Plugin\skills-gpu pull
```
