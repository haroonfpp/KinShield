# KinShield – In-Law & Step-Family Romance Safeguard
**Developer**: Haroon Rashid  
**Publisher**: Gamuters (`https://gamuters.com`)  
**Download Hub**: `https://download.gamuters.com/kinshield/`  
**Target Game**: *The Sims 4* (Base Game Compatible)  
**Patch Compatibility**: Patch 1.129.39+ (and all future patches)  
**Category**: Script Mod (`.ts4script`)  
**Dependencies**: None (100% standalone)  
**Conflict Risk**: 0% (Pure runtime method injection; zero XML overrides)

---

## 1. What is KinShield?

For over a decade, *The Sims 4* players have dealt with a glaring flaw in EA's relationship code: **the game only recognizes direct biological bloodlines** (parents, children, siblings, grandparents) when restricting romantic interactions.

Because EA’s code ignores marital ties and blended families:
* Sims autonomously flirt with their **mothers-in-law** or **fathers-in-law**.
* Married Sims make unwanted romantic advances toward their **brothers/sisters-in-law**.
* Sims autonomously develop romantic bars with their **step-parents** or **step-siblings**.

**KinShield** fixes this permanently. It is a lightweight, pure-Python script mod that acts as a genealogical safeguard. Whenever a romantic social interaction is evaluated in-game, KinShield checks whether the two Sims share an in-law or step-family connection. If they do, the autonomous romantic interaction is blocked before it can trigger.

---

## 2. Protected Family Relationships

KinShield automatically detects and shields all of the following family connections:

| Relationship Category | Specific Family Ties Protected |
| :--- | :--- |
| **Parents-in-law** | Mother-in-law, Father-in-law |
| **Children-in-law** | Son-in-law, Daughter-in-law |
| **Siblings-in-law** | Brother-in-law, Sister-in-law (Spouse's siblings & Sibling's spouses) |
| **Step-Parents** | Step-mother, Step-father (Parent's spouse who is not a biological parent) |
| **Step-Children** | Step-son, Step-daughter (Spouse's child who is not a biological child) |
| **Step-Siblings** | Step-brother, Step-sister (Child of a step-parent with no shared bloodline) |

---

## 3. Why KinShield Never Breaks or Conflicts (Technical Guarantee)

Most Sims 4 mods break whenever EA releases a new game update (patch) because they **override existing XML tuning files**. When EA changes a tuning file in a patch, any mod overriding that file causes UI glitches, LEs (Last Exceptions), or game crashes.

### The KinShield Architecture:
1. **Zero XML Tuning Overrides**: KinShield does not touch or override any EA XML resources.
2. **Pure Runtime Method Injection**: KinShield safely wraps the `Interaction.test()` method at runtime. When an interaction is tested:
   * Non-romantic interactions proceed untouched at full game speed.
   * Biological family interactions are already blocked by EA.
   * If two Sims are in-laws or step-family, KinShield returns a clean `TestResult(False)` so the interaction never appears or triggers autonomously.
3. **100% CC & Mod Compatibility**: 
   * Works alongside **MC Command Center (MCCC)**
   * Works alongside **WonderfulWhims** / **WickedWhims**
   * Works alongside **UI Cheats Extension**
   * Works alongside **Slice of Life**
   * Works with all custom content (hair, clothes, furniture)

---

## 4. How to Install KinShield

1. Download **`KinShield.ts4script`**.
2. Place the file directly into your Sims 4 Mods folder:
   * **Windows**: `Documents\Electronic Arts\The Sims 4\Mods\`
   * **Mac**: `Documents/Electronic Arts/The Sims 4/Mods/`
   *(Important: Script mods must not be nested more than one subfolder deep inside the Mods folder).*
3. Launch *The Sims 4*.
4. Go to **Game Options > Other**:
   * Ensure **Enable Custom Content and Mods** is checked.
   * Ensure **Script Mods Allowed** is checked.
5. Click **Apply Changes** and restart your game.

---

## 5. In-Game Console Commands (`Ctrl + Shift + C`)

KinShield works automatically in the background with zero setup. If you want to check its status or change settings, open the cheat console (`Ctrl + Shift + C` on PC/Mac) and type:

* **`kinshield.status`**  
  Displays the active protection status, version, and confirmation that KinShield is running.
* **`kinshield.mode auto`** *(Default)*  
  Blocks autonomous romance between in-laws and step-family, while leaving player-directed storytelling choices open.
* **`kinshield.mode all`**  
  Hard-blocks ALL romance (both autonomous and user-directed) between in-laws and step-family.
* **`kinshield.verbose`**  
  Toggles debug notifications in the console whenever an interaction is blocked.

---

## 6. About the Developer & Portal

* **Developer**: **Haroon Rashid** — Founder and Lead Editor of [Gamuters](https://gamuters.com), Android Game Developer (*Wordrix*), and Gaming Technology Analyst.
* **Official Website**: [Gamuters (gamuters.com)](https://gamuters.com) — Read in-depth guides on *The Sims 4*, game patch analyses, and gaming technology news.
* **Downloads Portal**: [Gamuters Downloads (download.gamuters.com)](https://download.gamuters.com) — Fast, clean, and malware-scanned game downloads, tools, and indie projects.
* **Bug Reports & Feedback**: Email `info@gamuters.com`.
