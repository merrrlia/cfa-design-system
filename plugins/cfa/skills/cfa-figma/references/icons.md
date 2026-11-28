# CFA Institute — icons

One pack, one style: outline, 1.5 px stroke, round caps, 24×24 frame with a 20×20 live area, one merged `Vector` per icon. Icons live on the **Icons** page of the design system file (`cmDofY8niC0zkvy6a5c7c5`).

- Names follow `Category / Name`. Categories: Arrows, Actions, Status, Objects, Nav.
- The single child layer is `Vector`; its **stroke** is bound to `icon/default`. Recolor an instance by replacing the Vector stroke with another bound token: `icon/muted`, `icon/accent`, `status/*/fg`, `text/*`. Never set a hex color.
- Prefer component icon properties over loose icon instances: Button → `Icon left` / `Icon right` (+ `Show icon …`), Input → `Leading icon`, Nav item → `Icon`, Icon badge → `Icon`, _Tab item → `Icon`.
- Loose icons (check lists, plan features) are 16 (`size/icon-s`) next to Caption/Body M, 20 next to Body L, 24 in navigation.
- Need an icon that is not here (e.g. Google logo, Settings, Bell)? Say so and suggest the closest one. Do not draw icons, do not import from other packs.

| Icon | Node id | Key | Typical use |
|---|---|---|---|
| Arrows / Chevron Left | `115:82` | `1bfde155ce62ad1e1cead760cdbbc48000f3115f` | Back (Top bar Back, Exit session) |
| Arrows / Chevron Right | `115:89` | `a5b357612d846b6b047e894f5c963d60da0645a2` | Row disclosure |
| Arrows / Chevron Down | `115:96` | `25dceeab8880d05898520bbe27b9ed015e427fa9` | Dropdowns, expandable rows |
| Arrows / Arrow Right | `115:103` | `edf04f68ca38d60ef97e8da134ddd005bf26921f` | "See plans →", continue links |
| Actions / Search | `115:111` | `804b498edda7489a25a09af86b19761eca64922f` | Search input (Input M leading icon) |
| Actions / Eye | `115:119` | `852d3a86b561927238f99975dfcc10507160b652` | Show password (icon variant of the Show action) |
| Actions / Eye Off | `115:128` | `452b7e51498b8659d7197ade897fc856d5406988` | Hide password |
| Actions / Pencil | `115:135` | `74466a8ecb2184a1cfc9ef7486c897572c4ed2e3` | Edit profile |
| Actions / Flag | `115:142` | `eb6f9c023d61e6d73c27315d55fe769b7f89f173` | Flag question |
| Actions / Log Out | `115:149` | `9080cfcfac5ae4c483efb5c4305e00a5979cf689` | Log out |
| Actions / Close | `115:156` | `39ec8cfee9cf8589dc4cae9f8bd78ea1dce751ed` | Close dialogs and alerts |
| Status / Check | `115:163` | `2480f4c66f3303cdfc6e46612642a9267f2951d4` | Success badge (Icon badge Success), password rules, plan features (stroke `status/success/fg`) |
| Status / Alert Circle | `115:171` | `71215d9a0620a6c9654e84fffc2fcdb0ad3596d0` | Error / warning alerts |
| Status / Info | `115:179` | `a84f78ada385b4834902cdad9c0f1c0d0d976672` | Info alerts, hints |
| Objects / Mail | `115:187` | `d9307b1a3495b46d4120188f366f40094d1b99c6` | Check your email, reset link sent, Sign up with Email |
| Objects / Book | `115:194` | `34a41099dd8b4aa2bb09ce23515d0c8c5f390ee4` | Learn any topic, readings |
| Objects / Zap | `115:201` | `4988f83b724711321d7a356a2cf92e72171f5420` | Prepare for exam, quick practice |
| Objects / Clock | `115:209` | `9a40e9153c48d8852ca302e631e04583fe0c0217` | Time, durations, timers |
| Nav / Home | `115:216` | `1b41b795a275c90b7dcd2b84dc2653c30ae01c1d` | Home (Sidebar, Tab bar) |
| Nav / Study Plan | `115:225` | `439f8def6ec8f8e051ed375cc57889ebc3d131e0` | Study plan |
| Nav / Practice | `115:234` | `44c62c51b8e58701005016cd55e469b410f32505` | Practice |
| Nav / Mock Exams | `115:242` | `1c8aab4748f6a584f624ca2f72bb0ae91b7e9a88` | Mock exams (Sidebar only) |
| Nav / Mentor | `115:249` | `c2266ed8f9135c2cc04ba82438551a4594cbcec8` | Mentor |
| Nav / Plans | `115:257` | `cdb0633e453b656a9c85de9637803a4501ec2839` | Plans & pricing (Sidebar only) |
| Nav / Profile | `115:265` | `37c9a21a2b8d2757100843b00b9d4f097e3c5321` | Profile |
