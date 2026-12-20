# "New Deal Alphabet Soup" — App Specification
### Unit 3 Interactive App · 11th Grade U.S. History (1920–1941) · *Common Build Standards apply (Pattern B — Standalone Widget)*

> 7th grade reading level for all student-facing text. **Federal Navy palette** (Section 4) — cool navy/gold, never the Texas brown/tan/parchment.

## 1. At a Glance
| **TEKS** | (16)(E) — describe how programs like the FDIC and the Social Security Administration continue to affect Americans today | **Type** | Clickable agency chart — single HTML, GitHub Pages, embedded in Wix |
|---|---|---|---|
| **Interaction** | A chart of acronym tiles grouped under FDR's **Three Rs** (Relief, Recovery, Reform). Tap any acronym to flip it into a card: what it did in the 1930s, and a clear **"Still Affects Americans Today? Yes / No"** badge. |

**Pitch:** The New Deal created so many new agencies that people joked it was "alphabet soup." Tap each one to find out what it actually did — and which ones are still part of your life right now.

## 2. Content Inventory (seven agency tiles)

| Acronym | Full name | Three Rs group | What it did | Still active today? |
|---|---|---|---|---|
| **FDIC** | Federal Deposit Insurance Corporation | Reform | Created by the 1933 Glass-Steagall Banking Act after thousands of bank failures wiped out savings. It insures bank deposits, so people no longer have to panic and start a "run" on their bank. | **Yes** — today it insures deposits up to $250,000 per depositor, per bank. This is why the U.S. hasn't seen a systemic bank-run panic since the Depression. |
| **SSA** | Social Security Administration (Social Security Act, 1935) | Reform | Created the first permanent federal system of social insurance: a retirement pension funded by payroll taxes, unemployment insurance, and aid for dependent children and the disabled. | **Yes** — in 2025 it provides benefits to over 73 million Americans; for many retirees it is their main source of income. |
| **CCC** | Civilian Conservation Corps | Relief | Gave young unemployed men paid jobs planting trees, building trails, and fighting erosion in national parks and forests. | **Ended in 1942** — but its parks, trails, and buildings are still in use today. |
| **WPA** | Works Progress Administration | Relief | Employed millions in public works — roads, bridges, schools, post offices — plus artists, writers, and musicians through project programs. | **Ended in 1943** — many WPA-built buildings, murals, and bridges are still standing and in use. |
| **NRA** | National Recovery Administration | Recovery | Set industry-wide codes for fair competition, minimum wages, and prices, trying to stop a "race to the bottom." | **No** — the Supreme Court struck it down as unconstitutional in *Schechter Poultry Corp. v. United States* (1935). |
| **AAA** | Agricultural Adjustment Act / Administration | Recovery | Paid farmers to produce less, to raise crop prices that had collapsed. | **No** — the Supreme Court struck down the original AAA in *United States v. Butler* (1936); a revised farm-support system followed later. |
| **TVA** | Tennessee Valley Authority | Reform / Recovery | Built dams across the Tennessee Valley to control flooding, generate electricity, and bring power to a poor rural region. | **Yes** — the TVA still generates and delivers power today. |

Every card also names the **Three Rs framework** in one line (Relief = immediate aid to people in need; Recovery = get the economy moving again; Reform = fix the structural problems so it can't happen again), so students see the pattern, not just isolated facts.

## 3. Build Notes
**Data shape:** `{ agencies: [{ id, acronym, fullName, group: 'relief'|'recovery'|'reform', whatItDid, activeToday: bool, activeNote }] }`. Chart layout: three columns/zones (Relief, Recovery, Reform) with tiles grouped under each; a tile can carry more than one tag (e.g., TVA) — render it in its primary column with a small secondary badge. Tapping a tile flips it (CSS 3D flip or expand) to reveal the card; the **Yes/No "Still Active Today?" badge** uses both color and a checkmark/x-icon so the distinction isn't color-only (colorblind-safe).

**Interaction detail:** A small legend at the top explains the Three Rs before the chart. An optional filter toggle ("Show only programs still active today") highlights FDIC, SSA, and TVA — reinforcing the TEKS's specific ask about *lasting* legacies. No scoring, no server — pure exploration widget per Pattern B.

**Palette (Federal Navy):**

| Token | Hex | Use |
|---|---|---|
| `--paper` | `#f6f7fb` | Page background |
| `--card` | `#ffffff` | Card/panel surfaces |
| `--ink` | `#20242b` | Body text |
| `--ink-soft` | `#565f6e` | Secondary text |
| `--brand` | `#1f3864` | Federal navy — headers, hero, accents |
| `--brand-deep` | `#152947` | Darker navy for gradients/hover |
| `--gold` | `#b8860b` | Muted gold accent (the "Still Active" checkmarks) |
| `--app` | `#2f6f8f` | Steel-teal — this app's accent color |
| `--line` | `#dde2ea` | Borders/dividers |

Hero gradient `linear-gradient(135deg,#152947,#1f3864 55%,#2c4a7c)`; rounded 14px cards; system UI font stack; footer **"Made for 11th Grade U.S. History · TEKS §113.41(d)(16)(E)."**

**Higgsfield prompts** (art direction on every prompt: *"Semi-realistic 1930s New Deal-era illustration, warm dignified tone, diverse workers and citizens shown with agency and specificity, no gore, no text/logos, wide or square framing suited to a small icon/vignette."*):
1. Hero banner — "A wide 1930s scene blending a bank teller window, a dam under construction, and young men planting trees on a hillside — three quiet vignettes suggesting Relief, Recovery, and Reform side by side."
2. FDIC tile art — "A small-town bank window with a reassuring 'Deposits Insured' sign, a calm customer at the counter, 1930s."
3. SSA tile art — "An elderly couple at a kitchen table reviewing a pension letter, warm and dignified, 1930s home."
4. CCC tile art — "Young men in work uniforms planting trees and building a trail in a forest, 1930s, cooperative and purposeful."
5. WPA tile art — "A construction crew finishing a stone bridge or post office, 1930s public-works site, diverse crew."
6. NRA/AAA tile art — "A farmer and a shopkeeper each holding a printed code notice, thoughtful expressions, 1930s."
7. TVA tile art — "A large hydroelectric dam under a bright sky, power lines running toward a small rural town."

**Model & effort workflow:** Fable writes all seven agency cards plus the Three Rs legend at 7th grade level, keeping the "still affects you today" framing sharp and factual. Sonnet builds the grouped chart, the flip/expand interaction, the filter toggle, and responsive layout, then wires in Higgsfield art. Opus is not needed — this is a straightforward click-to-reveal chart, the same proven pattern as the Texas apps. Build order: **Fable copy → Sonnet build → Higgsfield art → Sonnet polish → GitHub Pages → embed in Wix → test at phone width.**

Companion to Pass the New Deal — students learn what each agency did here, then debate and vote on them there.
