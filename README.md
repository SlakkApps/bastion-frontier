# Bastion Frontier

An endless, multi-biome HTML5 Canvas tower defense game built as a single self-contained [`index.html`](index.html) file. Designed with a huge full-bleed **28 × 16** widescreen battlefield (`1568 × 896`) and a collapsible **Wide / Theater Mode** (`Tab`) for long-term and second-monitor play.

## Features

- **Huge 28 × 16 Battlefield & Second-Monitor Layout:** Full-bleed responsive viewport with dynamic `ResizeObserver` aspect-ratio scaling, collapsible sidebar (`Wide` / `Panel`), `1× / 2× / 3× / 5×` speed, Auto-Wave toggle, and zero vertical scrolling on desktop.
- **Endless Waves & Biome Realm Shifts:** Paced waves `1–10` introducing every enemy archetype, followed by infinite procedural scaling waves with a **Biome Boss every 5 waves**. Defeating a boss grants a choice of permanent **Realm Relics** and lets you either stay and defend (+120g) or shift to a new biome (100% tower refund + 180g bonus).
- **5 Distinct Biomes:**
  - *Verdant Highlands* — Fertile Winds (+10% tower range)
  - *Scorched Caldera* — Thermal Updraft (+25% Fire & Burn damage, faster enemies)
  - *Frostbite Glaciers* — Permafrost (+30% Chill & Freeze duration, +12% enemy armor)
  - *Sunstone Dunes* — Desert Trade (+18% kill gold bounty, faster Sprinters)
  - *Abyssal Mire* — Venomous Mist (+30% Poison duration, regenerating Bosses unless Burned/Poisoned)
- **14 Unique Enemy Types:** Goblin Scout, Footman Grunt, Ironclad Knight, Dune Sprinter, Swarm Beetle, Plague Alchemist, Aegis Warden, Shadow Stalker, Brood Mother (splits into 3 hatchlings), Sky Wyvern (aerial), Obsidian Golem (stun-immune), Rift Imp (blinks forward), Siege Ram (ejects 2 grunts), and Realm Colossus Boss — all rendered with custom animated directional artwork and in-world status overlays.
- **12 Towers with 4 Tiers & Dual Apex Specializations:**
  - *Kinetic:* Ranger Watch, Siege Mortar, Deadeye Ballista, Quake Monolith
  - *Elemental:* Pyro Brazier, Cryo Spire, Tesla Coil, Venom Vat
  - *Arcane & Support:* Prism Obelisk, Gravity Well, Arcane Conduit, War Banner
  - Every tower features bespoke 3D-layered canvas graphics, upgrades `Lv 1 → 3`, a `Lv 4` dual Apex choice, targeting priorities (`First / Strong / Close / Weak`), and 75% sell refunds.
- **Dual Combo Engine & Codex:**
  - **10 Elemental Reactions:** Thermal Shock, Overload, Superconduct, Toxic Ignition, Acid Meltdown, Shatter, Singularity Collapse, Arcane Rupture, Conductive Corrosion, and Solar Eclipse.
  - **6 Adjacency Synergies:** Battery Grid, Shatter Battery, Spotter Team, Alchemical Furnace, Event Horizon, and Bastion Watch.
  - Built-in **Frontier Codex** tracking live combo triggers, synergies, and bestiary stats.
- **Audio & Persistence:** Synthesized Web Audio SFX with mute toggle and `localStorage` best wave, high score, and combo records.

## Controls

| Key | Action |
| --- | --- |
| `1–0`, `-`, `=` | Select tower to place |
| `Left Click` | Place tower / inspect placed tower |
| `Right Click` / `Esc` | Cancel placement / deselect / close Codex |
| `Space` | Pause / Resume |
| `F` | Cycle speed (`1× → 2× → 3× → 5×`) |
| `N` | Send next wave (early-send gold bonus) |
| `U` | Upgrade selected tower (`Lv 1–3`) |
| `S` | Sell selected tower |
| `Tab` | Toggle Wide / Theater Mode |

## Play

- **Locally:** Open `index.html` directly in any modern browser — no build step or server required.
- **GitHub Pages:** Enable **Settings → Pages → Build and deployment → Deploy from a branch (`main` / `(root)`)** to play from a live URL.
