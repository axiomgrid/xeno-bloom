# 🧬 XENO BLOOM: Deck 04

A zero-dependency, single-file **two-player tactical sci-fi survival board game** set aboard the deep-space survey vessel ***R.V. Hyperion***.

One player commands the rapidly mutating **Xeno Bloom**, trying to colonize the ship and consume its crew. The other commands the **22-member Survey Crew**, scrambling to test improvised shipboard tools against an alien biology whose weaknesses are **randomized every match**.

---

## 🚀 Play Instantly

- **Locally:** Clone or download this repo and open [`index.html`](index.html) directly in any modern web browser—no build step, server, or external dependencies required.
- **GitHub Pages:** Play directly in the browser at `https://axiomgrid.github.io/xeno-bloom/` (enable **Settings → Pages → Deploy from branch `main`**).

---

## 🌐 Two-Browser Multiplayer (Serverless WebRTC + JSON-RPC)

You can play a single synchronized match across **two different browsers, tabs, or computers** with zero backend server using built-in **WebRTC DataChannels (`RTCPeerConnection`)** and a **JSON-RPC 2.0** sync protocol:

1. **Player 1 (Host):** Click **🌐 P2P: Hotseat** in the top bar, choose your faction (**Xeno Bloom** or **Survey Crew**), and click **📡 Generate Offer Code** → **📋 Copy Offer**. Send the code to Player 2 (Discord, chat, email, etc.).
2. **Player 2 (Guest):** Open the game in another browser, click **🌐 P2P: Hotseat → 📥 Join Match**, paste Player 1's Offer Code, and click **📥 Accept Offer & Create Answer** → **📋 Copy Answer**. Send the Answer Code back to Player 1.
3. **Player 1 (Host):** Paste Player 2's Answer Code and click **🔗 Connect to Peer**.

Once linked:
- **Turn Enforcement:** Each browser controls only its assigned faction, while both players watch moves, bulkhead seals, dice rolls, Bio-Reaction card reveals, and victory screens live in real time.
- **Utilities:** Swap factions, trigger a manual state resync, send quick peer pings/chat messages, or disconnect back to Local Hotseat at any time.

### Network, NAT & Firewall Notes
- **How NAT traversal works:** Because the game is 100% serverless, WebRTC uses **UDP** (SCTP over DTLS) with public **STUN** servers (`stun.l.google.com:19302`, `stun1.l.google.com:19302`) plus local host candidates.
- **Works reliably on:** Two browsers on the same machine, most home/mobile routers (full-cone / restricted-cone NAT), and standard non-isolated local networks.
- **Known limitations:** Strict **Symmetric NATs**, **client-isolated Wi-Fi**, or **school/corporate firewalls that block outbound UDP** can prevent direct peer-to-peer hole-punching because no **TURN** relay server is bundled in this static HTML file.

---

## 🎮 How It Plays

Matches alternate between the **Xeno Bloom** player and the **Survey Crew** player on an interactive 23-sector blueprint of Deck 04.

### 🧬 Xeno Bloom Turn
1. **Bloom:** Choose one evolutionary stage to advance across the ship (capped by finite biomass supply pools):
   - **Apexes** (`3d6 ATK / 16 HP / 2 MOV`) spawn **Pods**
   - **Pods** (`0d6 ATK / 4 HP / 0 MOV`) hatch into **Crawlers**
   - **Crawlers** (`2d6 ATK / 10 HP / 1 MOV`) mature into **Apexes**
   - **Sporelings** (`1d6 ATK / 6 HP / 0 MOV`) regenerate into **Crawlers**
2. **Move:** Advance Apexes and Crawlers across corridors and rooms. Entering a sector with Crew or an energized Arc Barrier halts movement immediately. Only Apexes can breach sealed bulkheads.
3. **Assault:** Combine organisms in a sector to roll against a Crew member's HP threshold. Consuming a Crew member grants one attacker a **free Bloom**.

### 🧑‍🚀 Survey Crew Turn
1. **Move & Gear:** Navigate 22 distinct crew members (from `Cmdr. Vance` and `Dr. Lin` to `Loader Bot MK-4` and `Mochi` the ship hound), grab shipboard tools, deploy **Arc Barriers**, seal/unseal **Bulkheads**, arm **Core Scuttle** on the Command Deck, or launch **Escape Pods** (*Dart*, *Skiff*, *Shuttle*).
2. **Strike:** Use carried tools or team up in close-quarters brawls.
   - **Hidden Bio-Reactions:** The first time any of the **12 tool types** is field-tested, a random card is drawn from the **15-card Bio-Reaction Deck** and permanently locked for that tool type for the rest of the match—ranging from *Lethal Surge (5d6)* and *Neuro-Stasis* to disastrous *Mitosis Split (1d6 Sporelings)* or *Hyper-Bloom!*

### 🏆 Victory Conditions
- **Survey Crew Wins:** Purge every organism aboard the *R.V. Hyperion*, or arm the 3-turn **Core Scuttle** and evacuate at least one Crew member in an Escape Pod.
- **Xeno Bloom Wins:** Consume every Crew member remaining aboard the vessel.

---

## ✨ Features

- **Single self-contained HTML file** (`index.html`) with inline SVG ship blueprint, CSS styling, and synthesized Web Audio sound effects (with mute toggle).
- **Two Mission Profiles:** Full Deck 04 Outbreak (22 Crew / 29 Tools) and Rapid Containment Skirmish (12 Crew / 18 Tools).
- **Quality of Life:** Built-in Field Manual, live Bio-Lab reaction tracker, Ship Log, animated Dice Tray, Undo support, and automatic `localStorage` autosave.

---

## 📄 License

Released under the **MIT License**.
