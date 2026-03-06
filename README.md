# RSG Multicharacter V2

A fully custom, React-based multicharacter selection system for RedM (RSG Framework). Features cinematic character previews with walking animations, horse mounts, per-slot camera angles, and a Tebex-integrated slot unlock system.

## Features

- **React-based NUI** — Modern, responsive character selection UI built with React + TypeScript + Tailwind CSS
- **Cinematic Character Previews** — Each character slot has unique world coordinates, walking paths, idle animations, and camera angles
- **Horse Mount Support** — Characters can spawn mounted on horses during the selection screen
- **Full Skin Loading** — Characters render with their saved appearance (skin + clothes) via `rsg-appearance`
- **Slot Lock/Unlock System** — Lock character slots behind Tebex purchases with transaction ID verification
- **Multi-SQL Support** — Works with oxmysql, ghmattimysql, and mysql-async out of the box
- **Starter Items & Horse** — New characters automatically receive starter items and an optional starter horse
- **Logout & Re-select** — Players can log out and return to character selection without reconnecting
- **Third-Party Integration** — Other resources can trigger character selection via event
