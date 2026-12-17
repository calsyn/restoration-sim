@"
# Project: Restoration Simulator (Working Title)

## 1. Core Gameplay Loop
1. **Acquire:** Buy broken/dirty items from the Flea Market, Pawn Shop, or Junkyard (tiered by rarity & condition).
2. **Diagnose & Disassemble:** Inspect the item, unscrew outer casings, and remove broken components.
3. **Restore:** Clean rust/dirt (sponge, ultrasonic cleaner, sandblaster), solder/repair internal parts, and repaint/polish.
4. **Reassemble & Sell:** Put screws/parts back in place, appraise the final condition %, and sell for profit (or display in your workshop).
5. **Expand:** Upgrade workbench tools, unlock new restoration bays, and progress through item tiers.

## 2. Progression Tiers
* **Tier 1 (Desk - Manual Tools):** Vintage Watches, Retro Toys, Pocket Knives.
* **Tier 2 (Workbench - Precision & Cleaning):** Hand Tools, Retro Consoles, Smartphones.
* **Tier 3 (Heavy Bay - Power Tools & Welding):** Arcade Cabinets, Motorcycles, Classic Cars.

## 3. Monetization Plan
* **Game Passes (Permanent):**
  * `2x Cash` (Double sell payouts)
  * `Magnetic Screw Tray` (Auto-collects and auto-aligns screws)
  * `Power Tool Pack` (2x faster rust removal & polishing)
  * `VIP Workshop` (Exclusive metallic/chrome paints + private showroom)
* **Developer Products (Consumables):**
  * `Cash Packs` (Small, Medium, Large, Tycoon Vault)
  * `Instant Restore Token` (Completes current item immediately)
  * `Junkyard Luck Boost` (30-min higher spawn rate for Rare/Antique items)

## 4. Technical Architecture (Rojo + GitHub)
We use **Partially Managed Rojo** so code is version-controlled via Git while 3D models and UI are built in Studio Team Create.

### Folder Structure
```text
restoration-sim/
├── default.project.json       # Rojo mapping config
├── ARCHITECTURE.md            # AI & Team context doc (keep updated!)
├── src/
│   ├── server/                # ServerScriptService
│   │   ├── Main.server.luau
│   │   ├── DataManager.luau   # ProfileStore / DataStore saving
│   │   ├── ShopService.luau   # Item generation, buying & selling
│   │   └── RestoreService.luau# Validates repair steps & payouts
│   ├── client/                # StarterPlayerScripts
│   │   ├── Main.client.luau
│   │   ├── ToolController.luau# Screwdriver, sponge, sandblaster input
│   │   ├── CameraController.luau # Inspection zoom & orbit around items
│   │   └── UIController.luau  # Shop, inventory, and upgrade menus
│   └── shared/                # ReplicatedStorage
│       ├── ItemData.luau      # Master dictionary of all restorable items
│       ├── ToolData.luau      # Tool speeds, tiers, and upgrade costs
│       └── Remotes.luau       # Centralized RemoteEvent/Function definitions
