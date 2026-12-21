# Roblox Game Maker v1

Satu skill untuk membuat game Roblox dari ide sampai rilis. Menggabungkan empat skill jadi satu pintu masuk.

Dikompilasi oleh **s4tr1x** · Discord: **[LINK DISCORD, isi nanti]**

## Isi

| Modul | Fungsi |
|---|---|
| `modules/roblox-game-pipeline` | Alur lengkap: konsep, desain dan ekonomi, dunia, model, sistem, UI, VFX, audio, QA, rilis, live ops |
| `modules/studify` | Membangun di Studio dengan gaya stud (plastik berbintil) |
| `modules/roblox-ui-maker` | UI/GUI: dibuat di HTML dulu, lalu diimpor jadi ScreenGui |
| `modules/roblox-vfx` | Efek partikel: hit, slash, ledakan, spell, aura, beam, camera shake |

Setiap modul punya `MODULE.md` sebagai titik awal, plus `references/`, `scripts/`, dan `templates/` sendiri.

## Struktur repo

```
SKILL.md          router skill (pintu masuk)
README.md
CREDITS.md
LICENSE
LICENSES/         lisensi MIT asli
modules/
  roblox-game-pipeline/
  studify/
  roblox-ui-maker/
  roblox-vfx/
```

## Cara pakai

**Opsi A, clone langsung sebagai skill (paling mudah)**
```
git clone https://github.com/akatsukichicken685-cell/roblox-game-maker-v1 <folder-skills>/roblox-game-maker-v1
```
Lalu minta Claude hal seperti "buatkan game simulator Roblox" atau "buatkan UI shop". Skill akan memilih modul yang tepat.

**Opsi B, hanya `SKILL.md`**
Pasang `SKILL.md` saja sebagai skill. Saat dipakai, skill akan meng-clone repo ini sendiri untuk mengambil referensinya.

## Kebutuhan alat (tergantung modul)

- python3 (PIL, numpy), node 22+, Google Chrome (UI maker)
- Server MCP Roblox Studio yang bisa menjalankan Luau dan mengimpor `.rbxmx` (ditulis untuk MCP `robloxstudio`)
- Blender MCP, ffmpeg (opsional, untuk VFX)

Tiap modul menjelaskan kebutuhannya sendiri di `MODULE.md`.

## Credit dan lisensi

Dikompilasi dan digabung oleh **s4tr1x**. Keempat modul adalah karya aslinya masing-masing, berlisensi MIT:

- RoClicks (roclicks.gg): pipeline, studify, ui-maker, vfx
- VFX diadaptasi dari `roblox-animation-vfx` milik Roqer (github.com/S4US/Roqer) oleh TabooHarmony

Catatan hak cipta asli wajib tetap ikut di setiap salinan. Lihat `CREDITS.md`, `LICENSE`, dan `LICENSES/`.
