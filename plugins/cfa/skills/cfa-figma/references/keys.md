# CFA Institute — component keys

Source: Figma file `cmDofY8niC0zkvy6a5c7c5` (CFA institute), one page per component (Components section of the page list). Mobile navigation (Top bar, Tab bar) lives on its own pages.

How to insert:
- In another file (library published): `const set = await figma.importComponentSetByKeyAsync(setKey)` and pick the variant by name, or `await figma.importComponentByKeyAsync(variantKey)` for one variant. Then `.createInstance()`.
- Inside the source file: `(await figma.getNodeByIdAsync(nodeId))` and pick from `.children` by `variantProperties`.
- Set properties with `instance.setProperties({...})`. Text / boolean / instance-swap keys have a `#id` suffix: find them by prefix in `instance.componentProperties`.
- Components starting with `_`, plus `Segmented item` and `Tab`, are building blocks: never insert them directly (exception: `_Card slot` is the default Card content, swapped for a local component).

| Component | Page | Node id | Key | Type |
|---|---|---|---|---|
| Button | Button | `117:219` | `e9b5b50a63ce9b9b263a39a3c64e3c5ce81b71c8` | set |
| Input | Input | `118:98` | `3b1956ce23ec091362b1214173434e43b37a13a8` | set |
| Checkbox | Checkbox | `119:43` | `c9dc64d359568e95fdfff746ae9628c05198d7e6` | set |
| Radio | Radio | `119:83` | `d41df3dd25d544f1823d94deb9545d3c1d87b0bf` | set |
| Switch | Switch | `119:101` | `538d404b3590e28f1fd7b9273fc00c71b9c4c5d5` | set |
| Choice card | Choice card | `120:86` | `ee9aab512d03bb1313b90479d0a41ca6748832e0` | set |
| Segmented | Segmented | `121:161` | `583e88216bb38acc5e5ef015b6c531eb0bd727ca` | component |
| Tabs | Tabs | `121:188` | `289c16b7ce47de9c68a03a2f95c8f372f115e2fe` | component |
| Badge | Badge | `121:22` | `3a98b37e516035cc0ec8470fa4d6751c5b4142fb` | set |
| Alert | Alert | `121:54` | `996aa5d4488be3d88388c02a2ac717b4fa536073` | set |
| Progress | Progress | `121:80` | `0fd523182d0769ae7f8fcb674bfae994eb9a3c50` | set |
| Avatar | Avatar | `121:94` | `8ec755e1a5c01f8c1246e52db0f0da7eaad14251` | set |
| Icon badge | Icon badge | `121:124` | `8ae17e6aad5f0e0c059352d9dd6cca172509a8a0` | set |
| OTP digit | OTP digit | `121:138` | `d29649b6631f9b952b40120a95b9a3b07b826db0` | set |
| Nav item | Nav item | `121:225` | `814f4d34ca169545fbd6e6424b6bee6612bf9fa2` | set |
| Sidebar | Sidebar | `121:345` | `5ee989528096a48e8ffd214db5394d910acbd365` | component |
| Step | Step | `121:249` | `b17a061033303648b77a180f1e7a0cb1b2ea84ba` | set |
| Question pill | Question pill | `121:263` | `86500203be7386167ee97a64bfa4f7c7f6c8f66e` | set |
| List item | List item | `121:301` | `3e92365bba36c4578e109581d98e82380bc504b9` | set |
| Card | Card | `121:325` | `6325b7c42e2c02d4c8dac9546e4d349f940cf9ec` | set |
| Stat | Stat | `121:339` | `295b49d58221a7d6272cd32d14d1794e422425b2` | set |
| Top bar (mobile) | Top bar | `144:315` | `ba70a986d858ac57ad4f8dd17edf28d301690b1c` | set |
| Tab bar (mobile) | Tab bar | `144:292` | `5a8dd7a24f808ed46eaeb9dbdb331893b300d6e1` | set |
| _Tab item (private) | Tab bar | `144:161` | `83265a9f8a1681cce525114baec0f853e87a051f` | set |
| Segmented item (private) | Segmented | `121:160` | `e5e3ade98239b6350a6fa0c6ec20a67ec9f559ce` | set |
| Tab (private) | Tabs | `121:187` | `5a39d1fe21efd9cffeb50ca6f7db67d83342ead0` | set |
| _Card slot (private) | Card | `121:307` | `207a6bcc45730c9abb6c5c92542a835d2c9bd1ae` | component |
| Flow / Heading (flow sections only) | _service | `203:12` | `e9d0078c976ac1e7f81831cf09e1ea7d6476ed83` | set |

---

## Button

Primary (brand gradient + Shadow/Brand glow) = the ONE main action of a screen or card. Secondary (white, card shadow) = alternatives next to Primary (Skip, Current plan, Continue with Google) and header actions in Size M (Edit profile, Flag). Ghost = low-emphasis / text actions (Back, Show, Forgot password?, Log out, Change the goal, inline links like "Sign in"). Size L (56) for auth, onboarding, pricing and footer CTAs; Size M (40) inside cards, headers and inline rows. States: Hover, Focus, Disabled (form incomplete), Loading (request in flight). Full width = set the instance to Fill; never detach.

| Property | Type | Values / default |
|---|---|---|
| `Label#117:0` | TEXT | `Button label` |
| `Show icon left#117:31` | BOOLEAN | `false` |
| `Icon left#117:62` | INSTANCE_SWAP | default `115:194` (Book) |
| `Show icon right#117:93` | BOOLEAN | `false` |
| `Icon right#117:124` | INSTANCE_SWAP | default `115:103` (Arrow Right) |
| `Variant` | VARIANT | Primary / Secondary / Ghost |
| `Size` | VARIANT | L / M |
| `State` | VARIANT | Default / Hover / Focus / Disabled / Loading |

| Variant | Node id | Key |
|---|---|---|
| Variant=Primary, Size=L, State=Default | `117:9` | `d84fc1f9be9d80a62d8a18cd8735964474564a90` |
| Variant=Primary, Size=L, State=Hover | `117:16` | `fe0bc4bf0bdd04d8780b27a21a037c8b24a0a20d` |
| Variant=Primary, Size=L, State=Focus | `117:23` | `d0347272ae18c0298bfbecc542c9d239b6533ea0` |
| Variant=Primary, Size=L, State=Disabled | `117:30` | `781813673147d140aa1c8127bb3596cf6b707b13` |
| Variant=Primary, Size=L, State=Loading | `117:37` | `8456fbc93ce2e2e2c1188307bdd049fff33d18dd` |
| Variant=Primary, Size=M, State=Default | `117:44` | `dc8bc1e4e070ca17fd5f534c65ee2c827370acc7` |
| Variant=Primary, Size=M, State=Hover | `117:51` | `33b9376f15abbf3f28ae5a0c4f84457e0b249117` |
| Variant=Primary, Size=M, State=Focus | `117:58` | `acc2437d2ee391812bc0990c4cc42fab27eb7ac6` |
| Variant=Primary, Size=M, State=Disabled | `117:65` | `ae5409fd837ab9048bab7dd9b42d939ba0dd3937` |
| Variant=Primary, Size=M, State=Loading | `117:72` | `fe8646d3bcb6aa3ed4a0165854e7af0007c61369` |
| Variant=Secondary, Size=L, State=Default | `117:79` | `855e13678c24ce5cc22c08fbf4b569da96b4c29e` |
| Variant=Secondary, Size=L, State=Hover | `117:86` | `87b1342d415cd6038ba1f2ba09f17f98593eab68` |
| Variant=Secondary, Size=L, State=Focus | `117:93` | `d5a0ad2f75e7eece29caefe099005f7ada610a8f` |
| Variant=Secondary, Size=L, State=Disabled | `117:100` | `6232318b4093f1e3822b811983a7769ca620952e` |
| Variant=Secondary, Size=L, State=Loading | `117:107` | `11ffead666647725585a36f077292e6f5a42f19d` |
| Variant=Secondary, Size=M, State=Default | `117:114` | `c5b13f2a3be3c2469f30a81f447d12dd4e9311eb` |
| Variant=Secondary, Size=M, State=Hover | `117:121` | `c300ee8597e1614ed891b01d75e7f8bfa7d29a1d` |
| Variant=Secondary, Size=M, State=Focus | `117:128` | `0f0114aec84ad27c2cb304e1bf9f95b63057f4c3` |
| Variant=Secondary, Size=M, State=Disabled | `117:135` | `11e07b2eb4d775795925491850a3aeb6365eff96` |
| Variant=Secondary, Size=M, State=Loading | `117:142` | `abc5d5ffb708c877e6ab6dc1c21a1483d9ebeec9` |
| Variant=Ghost, Size=L, State=Default | `117:149` | `7ab4e207fd3c892639dcc2aac552eb67990d28ee` |
| Variant=Ghost, Size=L, State=Hover | `117:156` | `1fa70f2428178ddc7147c28a5473f4fd150fad11` |
| Variant=Ghost, Size=L, State=Focus | `117:163` | `adeaea631aa506cd00f1c20fc7dc5512d0ebad7a` |
| Variant=Ghost, Size=L, State=Disabled | `117:170` | `3142f35dc29091320859644adf990bda6331fa10` |
| Variant=Ghost, Size=L, State=Loading | `117:177` | `41bffcbdcc922f05ffbaff5786a1524c24e8812c` |
| Variant=Ghost, Size=M, State=Default | `117:184` | `6f73c9b6967e6ed602427975a2b6b8d56b667adb` |
| Variant=Ghost, Size=M, State=Hover | `117:191` | `373e55f90c4acd5ec87b7e492ce91f703301e5f7` |
| Variant=Ghost, Size=M, State=Focus | `117:198` | `07d7b976b0152c36d0ac064b7e58753aaa4fa89f` |
| Variant=Ghost, Size=M, State=Disabled | `117:205` | `e63811a06d6858efac27e555e3a842098324e3e3` |
| Variant=Ghost, Size=M, State=Loading | `117:212` | `4ca2da88e83228db55a829b77ec0314daabb5697` |

## Input

Single-line text field with label above. Size L (56) for auth, onboarding and profile forms; Size M (40) for search (Show label off, Show leading icon on, Leading icon = Search). States: Default (placeholder), Filled, Focus, Error (Show helper with the fix), Success, Disabled. Password: Show action on, Action = "Show" / "Hide". Keep a visible label in forms; the placeholder is an example, not the label. Width: Fill the form column.

| Property | Type | Values / default |
|---|---|---|
| `Label#118:0` | TEXT | `Email` |
| `Value#118:13` | TEXT | `you@example.com` |
| `Helper#118:26` | TEXT | `Helper text` |
| `Action#118:39` | TEXT | `Show` |
| `Show label#118:52` | BOOLEAN | `true` |
| `Show helper#118:65` | BOOLEAN | `false` |
| `Show leading icon#118:78` | BOOLEAN | `false` |
| `Leading icon#118:91` | INSTANCE_SWAP | default `115:111` (Search) |
| `Show action#118:104` | BOOLEAN | `false` |
| `Size` | VARIANT | L / M |
| `State` | VARIANT | Default / Filled / Focus / Error / Success / Disabled |

| Variant | Node id | Key |
|---|---|---|
| Size=L, State=Default | `118:2` | `6fc66af46ba05cac4cc2b2889c13fea9c3109f3c` |
| Size=L, State=Filled | `118:10` | `a6b06147a86b77a70d52abae6f7c48284192f6fe` |
| Size=L, State=Focus | `118:18` | `4d306f82592ef75d02738f966d764eeed57c5aa9` |
| Size=L, State=Error | `118:26` | `21f118f5c0769f1fa6d4374e66a355b73e5fd78a` |
| Size=L, State=Success | `118:34` | `fd085d389f488a7894c8e12391dd62fe01c63f2f` |
| Size=L, State=Disabled | `118:42` | `4c8c5a4921a87037001908e88cb78d18a3c6e0d0` |
| Size=M, State=Default | `118:50` | `65bf452fe6fb4f422520a34012b02f332e6058e4` |
| Size=M, State=Filled | `118:58` | `a66a865badabbb8912a2f7a075f7b5bee8d0d923` |
| Size=M, State=Focus | `118:66` | `21c5c2019e53389dee07f6d75d05e3e46bdd19d6` |
| Size=M, State=Error | `118:74` | `99065e012bb7b2d633c6ce6c9d8915bad2e52ecd` |
| Size=M, State=Success | `118:82` | `f3550842ce3042d58ef0d1ebfb40ac40e52b1110` |
| Size=M, State=Disabled | `118:90` | `dbdd1909f8c27bcaaaa0a48d97aa999af6dc1267` |

## Checkbox

Binary choice that combines with others or confirms consent (Terms & Conditions, task done in Today's plan). Checked uses the brand gradient. Radio for one-of-many, Switch for settings that apply immediately.

| Property | Type | Values / default |
|---|---|---|
| `Label#119:0` | TEXT | `I agree to the Terms & Conditions` |
| `Show label#119:9` | BOOLEAN | `true` |
| `Checked` | VARIANT | false / true |
| `State` | VARIANT | Default / Hover / Focus / Disabled |

| Variant | Node id | Key |
|---|---|---|
| Checked=false, State=Default | `119:3` | `707ef7a0d3b9bbe11306a6b22f24ceb2332b57c2` |
| Checked=false, State=Hover | `119:8` | `b36f62d78ed0414e46a9d82e385e44a322a57ed3` |
| Checked=false, State=Focus | `119:13` | `52d4f4330ac319a7236d7a608b58e6cee983525e` |
| Checked=false, State=Disabled | `119:18` | `78c78ca568e91769f5074031a198d9f00ffc7ceb` |
| Checked=true, State=Default | `119:23` | `adac761e5c9edb16ca8b0b3240a195e1448014af` |
| Checked=true, State=Hover | `119:28` | `d85e857be86abcf21b54cd0a5024c31f5b2aec28` |
| Checked=true, State=Focus | `119:33` | `ce581aceffe4b98fa3dcee4fb2777c5404513208` |
| Checked=true, State=Disabled | `119:38` | `daf6fdf12376e430dc3774435872324222dfc87b` |

## Radio

One-of-many indicator. Standalone for short lists; for onboarding questions use Choice card (Indicator=Radio) instead.

| Property | Type | Values / default |
|---|---|---|
| `Label#119:18` | TEXT | `Level I` |
| `Show label#119:27` | BOOLEAN | `true` |
| `Selected` | VARIANT | false / true |
| `State` | VARIANT | Default / Hover / Focus / Disabled |

| Variant | Node id | Key |
|---|---|---|
| Selected=false, State=Default | `119:51` | `aaed1d2a897b8b821f0e667cb9619cbf32934592` |
| Selected=false, State=Hover | `119:55` | `39a5fc458fd0c936e280a0d4301b0b10227cca1c` |
| Selected=false, State=Focus | `119:59` | `bd5d1d37750e1a2edabec64c02b07f52339814d3` |
| Selected=false, State=Disabled | `119:63` | `ef5edeca6512d8bfb16b51e95e592148f9a4a572` |
| Selected=true, State=Default | `119:67` | `9212cda3611f9179c678a026ec2cee493dfc5d70` |
| Selected=true, State=Hover | `119:71` | `9393f37a7c6bb6939a5e430004e2924962806b57` |
| Selected=true, State=Focus | `119:75` | `3137e9d8788f42f96314862be391271adb61b087` |
| Selected=true, State=Disabled | `119:79` | `bb99d50df5fbe3f4fee15d4425f3b00daeecc464` |

## Switch

On/off for settings that apply immediately (notifications, reminders). Checked = brand gradient. No text inside: put the setting name in a Body/M text next to it (row: text Fill + switch).

| Property | Type | Values / default |
|---|---|---|
| `Checked` | VARIANT | false / true |
| `State` | VARIANT | Default / Focus / Disabled |

| Variant | Node id | Key |
|---|---|---|
| Checked=false, State=Default | `119:89` | `ef7def216dc019427415e4e0958259256538f8eb` |
| Checked=false, State=Focus | `119:91` | `d1dde9b6312c540ae47147b094abc57558795174` |
| Checked=false, State=Disabled | `119:93` | `ea4710b86f1ebbf601e38a5c7abf58392d567015` |
| Checked=true, State=Default | `119:95` | `8303e1b7034991ad17654aa3e085a33ea84b9d8c` |
| Checked=true, State=Focus | `119:97` | `99b996162ce83742ecec343a274431bc46675bf2` |
| Checked=true, State=Disabled | `119:99` | `60a590de3f153202ce772d93a4aaa260bbe7a6a4` |

## Choice card

Large selectable option. Indicator=Radio: onboarding questions (level, exam date, weekly time, reminders) with optional description. Indicator=Letter: test answers A–D (Show description off; after checking, Description = "Your answer" / "Correct answer"). States: Default, Hover, Selected (border/selected 2px), Correct / Incorrect (after Check answer), Disabled. One Selected per group; stack with gap space/12, Fill width.

| Property | Type | Values / default |
|---|---|---|
| `Title#120:0` | TEXT | `Level I` |
| `Description#120:13` | TEXT | `Tools and basic concepts` |
| `Show description#120:26` | BOOLEAN | `true` |
| `Letter#120:39` | TEXT | `A` |
| `Indicator` | VARIANT | Radio / Letter |
| `State` | VARIANT | Default / Hover / Selected / Correct / Incorrect / Disabled |

| Variant | Node id | Key |
|---|---|---|
| Indicator=Radio, State=Default | `120:2` | `1d11a9ecd2959166ff3eadae28b16d3c81976a88` |
| Indicator=Radio, State=Hover | `120:10` | `149fae72605a3df1dd58f72e43d47c5495b604a4` |
| Indicator=Radio, State=Selected | `120:18` | `8c67cfc5484f9c81e25fad78d2ff7903e55eed89` |
| Indicator=Radio, State=Correct | `120:26` | `92c6fc12ba1b7149310e44e08246296e7e4dabc7` |
| Indicator=Radio, State=Incorrect | `120:34` | `644a74d91b89974ab17093020d06b2e96e4dab11` |
| Indicator=Radio, State=Disabled | `120:42` | `4f2609f393455d8ea797d9ed6e16e1ca51e4dcc3` |
| Indicator=Letter, State=Default | `120:50` | `80744edcbb233afb475b0a361bcf77ecc32156ef` |
| Indicator=Letter, State=Hover | `120:56` | `43cc7f8d9c7fbd97e05ce61de70bc72a821e7446` |
| Indicator=Letter, State=Selected | `120:62` | `a40022f49a30733ed0ec16e2ebb2a3504504f9bd` |
| Indicator=Letter, State=Correct | `120:68` | `3fb75c36651b06f8802384150e95ab5e75b35d4e` |
| Indicator=Letter, State=Incorrect | `120:74` | `4b67dcf001162207484e422d9a1820a8a7daf552` |
| Indicator=Letter, State=Disabled | `120:80` | `0218c1af2f7be966347ffff0dd5240d179b903c2` |

## Segmented

Switches between 2–3 views of the same content (Monthly / Annual billing). Single component, no own properties. Nested instances `Option 1`, `Option 2` (Segmented item): change the selection with `setProperties({Selected: 'true'|'false'})` on those children; the Annual option shows a "Save 20%" badge (Show badge). Hug width, centered on mobile.

| Variant | Node id | Key |
|---|---|---|
| (component) | `121:161` | `583e88216bb38acc5e5ef015b6c531eb0bd727ca` |

### Segmented item (private)

| Property | Type | Values / default |
|---|---|---|
| `Label#121:56` | TEXT | `Monthly` |
| `Show badge#121:61` | BOOLEAN | `false` |
| `Selected` | VARIANT | true / false |
| `State` | VARIANT | Default / Hover |

| Variant | Node id | Key |
|---|---|---|
| Selected=true, State=Default | `121:144` | `08f24271d4c7b85ad20617b26c4fc2e8400c4d9f` |
| Selected=true, State=Hover | `121:148` | `ac3e0aced0117b92789391a59e420db8f55afa20` |
| Selected=false, State=Default | `121:152` | `54acbc9deeb603a71e9c1019f2ee4ffbdff4c8be` |
| Selected=false, State=Hover | `121:156` | `37dc3845d9c7d6b477b602d59fe6025877cfd61e` |

## Tabs

Section navigation inside a page (Profile: Overview, Study preferences, Notifications, Billing, Security). Single component, 800 wide, nested `Tab 1`…`Tab 5` (Tab). Change labels / Selected on the nested tabs; hide unused tabs instead of detaching. On mobile put Tabs inside a frame with clip content + horizontal scrolling. For switching views of the same data use Segmented.

| Variant | Node id | Key |
|---|---|---|
| (component) | `121:188` | `289c16b7ce47de9c68a03a2f95c8f372f115e2fe` |

### Tab (private)

| Property | Type | Values / default |
|---|---|---|
| `Label#121:66` | TEXT | `Overview` |
| `Selected` | VARIANT | true / false |
| `State` | VARIANT | Default / Hover |

| Variant | Node id | Key |
|---|---|---|
| Selected=true, State=Default | `121:175` | `76f20d49781b6903eeed1610844995241478c039` |
| Selected=true, State=Hover | `121:178` | `bb6e01dc3af051c9a839e83c48769a0201d48133` |
| Selected=false, State=Default | `121:181` | `9bfeb8b18058b6ffb714f4b8bd36abb4796a9628` |
| Selected=false, State=Hover | `121:184` | `4abb1d60ca5fecd2f059555f91fbe0a9ea4308c9` |

## Badge

Short status label (1–3 words), never clickable. Solid Accent = "Most popular". Soft Success = positive status ("On track · 68% of plan done", "Done", "Up 6% from your last session"). Soft Accent = "Today". Soft Warning = weak topic. Soft Error = failed / expired. Soft Neutral = "Planned", counts, meta.

| Property | Type | Values / default |
|---|---|---|
| `Label#121:0` | TEXT | `Most popular` |
| `Tone` | VARIANT | Accent / Success / Warning / Error / Neutral |
| `Style` | VARIANT | Soft / Solid |

| Variant | Node id | Key |
|---|---|---|
| Tone=Accent, Style=Soft | `121:2` | `990871bde64c2df5f764898e22f8fa042c7446c8` |
| Tone=Accent, Style=Solid | `121:4` | `7f834f2512f6dff7ed830bca4c06cbf08ab42e15` |
| Tone=Success, Style=Soft | `121:6` | `d58895ea10dbb8604eb5857a8a63efe26301051f` |
| Tone=Success, Style=Solid | `121:8` | `d96175ff5ea6e66591fc812101359cb5d25237fa` |
| Tone=Warning, Style=Soft | `121:10` | `c3eccc76954e819f1c9e8938fbd3b5fcf68a6bb7` |
| Tone=Warning, Style=Solid | `121:12` | `1a10542f15de2fe736b1d80dced9923557f9cbd4` |
| Tone=Error, Style=Soft | `121:14` | `fd6231f42dc6aec9f10aab351af679d220c5784c` |
| Tone=Error, Style=Solid | `121:16` | `53323c422d9209ea2fbfd785a4f083b91ff007c6` |
| Tone=Neutral, Style=Soft | `121:18` | `2bd600a870551253a9de97b27ed912d5a0c80ba7` |
| Tone=Neutral, Style=Solid | `121:20` | `b3a457b66374edd03971cc62d1d43a6acaae9f57` |

## Alert

Inline message about the whole form or page. Error = request failed / wrong credentials (above the form). Success = action done. Info = neutral hint ("Can't find it? Check your spam folder."). Warning = attention needed (plan limit almost reached). Field-level errors go in Input helper, not in Alert.

| Property | Type | Values / default |
|---|---|---|
| `Message#121:11` | TEXT | `Banner message goes here` |
| `Show icon#121:16` | BOOLEAN | `true` |
| `Show close#121:21` | BOOLEAN | `false` |
| `Tone` | VARIANT | Error / Warning / Success / Info |

| Variant | Node id | Key |
|---|---|---|
| Tone=Error | `121:30` | `f01254eecb927d908d008d9f580e787f08fe91bc` |
| Tone=Warning | `121:36` | `4c3ad89704b072cb47015f43d519387c4c5712bc` |
| Tone=Success | `121:42` | `6a77031663ef99db54706a8ac9d2aa4614bcf896` |
| Tone=Info | `121:48` | `591c3b8e14f8fa85c5cdd2166f91077379ea2b27` |

## Progress

Linear progress (study plan phases, readiness by topic, plan usage, question x of y). Accent = default; Success = on track / ≥ 70%; Warning = weak topic (< 50%). Show header off for bare bars (Continue studying, session header). **Known limitation:** the Fill layer is fixed at 64% of the track and resizing it inside an instance does not apply — the bar always shows 64%; the Value text is correct. Say so when the exact fill matters.

| Property | Type | Values / default |
|---|---|---|
| `Label#121:26` | TEXT | `Quantitative Methods` |
| `Value#121:30` | TEXT | `64%` |
| `Show header#121:34` | BOOLEAN | `true` |
| `Tone` | VARIANT | Accent / Success / Warning |

| Variant | Node id | Key |
|---|---|---|
| Tone=Accent | `121:62` | `220e19dd37ee0b640ebd2dfed76b37fe9c5b83ea` |
| Tone=Success | `121:68` | `f824c99bf4d40b2ba0a0966129a956df99daf549` |
| Tone=Warning | `121:74` | `6d42409dabb94810300c8d0cee932a883a2e7077` |

## Avatar

Initials on the brand gradient. S 32 — Top bar (mobile), lists; M 40 — desktop header; L 64 — profile header. Two uppercase letters.

| Property | Type | Values / default |
|---|---|---|
| `Initials#121:38` | TEXT | `KS` |
| `Size` | VARIANT | S / M / L |

| Variant | Node id | Key |
|---|---|---|
| Size=S | `121:88` | `3a7d59c11482dcce3ddb5826382c4fdfafeaa78e` |
| Size=M | `121:90` | `9153477d51ff8cb2bccda2aea7e33d428a396f8c` |
| Size=L | `121:92` | `667b685fdca8b5b2d5046f92c0410d6b1a272a01` |

## Icon badge

Round icon container. L 72 — hero of confirmation screens (Accent + Mail on "Check your email" / "Reset link sent", Success + Check on "You're all set"). M 48 — feature list items (Learn any topic, Prepare for exam). Pick the icon with the Icon swap, never a new variant.

| Property | Type | Values / default |
|---|---|---|
| `Icon#121:42` | INSTANCE_SWAP | default `115:187` (Mail) |
| `Tone` | VARIANT | Accent / Success / Error / Neutral |
| `Size` | VARIANT | M / L |

| Variant | Node id | Key |
|---|---|---|
| Tone=Accent, Size=M | `121:100` | `6f7b0e0970b64d176ef55f029990cd96a3bce4e8` |
| Tone=Accent, Size=L | `121:103` | `7dfdf4284a51c5d466b79dcdda2a667d8be5c30c` |
| Tone=Success, Size=M | `121:106` | `61398d2bb6c99458ae4639f5344a5d86926113a8` |
| Tone=Success, Size=L | `121:109` | `9cd1f28f6c2507dbcb902e302efa6f501190e6d0` |
| Tone=Error, Size=M | `121:112` | `597e7820fdf216aa4b4eacce90d1d37f2a461d50` |
| Tone=Error, Size=L | `121:115` | `ff09203af4f143e9498452f9386a55443e35d603` |
| Tone=Neutral, Size=M | `121:118` | `2e305672f8d5886adc1e9c08fc1f6552fd84f39f` |
| Tone=Neutral, Size=L | `121:121` | `a3255930fb196dbff808c98ccedbcb6bb2503394` |

## OTP digit

One cell of the email confirmation code. The product uses 4 cells: row with gap space/12 (desktop: hug; mobile: each cell Fill). Exactly one Focus cell; Error on all cells after a wrong code.

| Property | Type | Values / default |
|---|---|---|
| `Digit#121:51` | TEXT | `4` |
| `State` | VARIANT | Empty / Filled / Focus / Error |

| Variant | Node id | Key |
|---|---|---|
| State=Empty | `121:130` | `22dc4dc4d605069b3fc41fa299621c79e71072d1` |
| State=Filled | `121:132` | `4b56b9682954b45212016a45e054b07ffb74d9c8` |
| State=Focus | `121:134` | `17ca0fc5d453625aab4a885b0b0e654c26c9f7d0` |
| State=Error | `121:136` | `ac77f3bae0f8b2312488ee388d868fd89e632ee3` |

## Nav item

Desktop sidebar link (inside Sidebar already). Exactly one Active = current section. Icons from Nav / ….

| Property | Type | Values / default |
|---|---|---|
| `Label#121:71` | TEXT | `Home` |
| `Icon#121:76` | INSTANCE_SWAP | default `115:216` (Nav / Home) |
| `State` | VARIANT | Default / Hover / Active / Focus |

| Variant | Node id | Key |
|---|---|---|
| State=Default | `121:209` | `8738fd925bfc9e287471f2532d81bc08b8392ac7` |
| State=Hover | `121:213` | `01d5230e35e8f9b6804a649280c17ee75c44ba43` |
| State=Active | `121:217` | `84f0b9e3e0f37287f59c331f8abb7c99f5ee6de5` |
| State=Focus | `121:221` | `8c024c3d08dd6cfc656e1f46c1c3fa8484aaf385` |

## Sidebar

Desktop app navigation, 240 × 900, left edge (Home, Study plan, Practice, Mock exams, Mentor, Plans & pricing, Profile). Set the current section by switching that nested Nav item to State=Active and the Home item to Default. Plan widget = free-plan usage; hide it for paid users.

| Property | Type | Values / default |
|---|---|---|
| `Plan title#121:144` | TEXT | `Free plan` |
| `Plan meta#121:145` | TEXT | `38 of 50 practice questions used` |
| `Show plan widget#121:146` | BOOLEAN | `true` |

| Variant | Node id | Key |
|---|---|---|
| (component) | `121:345` | `5ee989528096a48e8ffd214db5394d910acbd365` |

## Step

One step of the onboarding stepper (Level → Exam date → Weekly time → Reminders). Desktop: stack all four vertically in the left panel, gap space/16 (Done / Current / Upcoming). Mobile: one Current step + Caption "Step N of 4" in a row (space-between); after the last step: State=Done, Label "Plan ready".

| Property | Type | Values / default |
|---|---|---|
| `Label#121:81` | TEXT | `Level` |
| `Index#121:85` | TEXT | `1` |
| `State` | VARIANT | Done / Current / Upcoming |

| Variant | Node id | Key |
|---|---|---|
| State=Done | `121:231` | `41ce5456b27f07bd897fcfb7f57e72fc2fa11df2` |
| State=Current | `121:237` | `ffccac5b4ed93c1f8e6f509bf2d954ebb3a05468` |
| State=Upcoming | `121:243` | `f67a511df9811c1565b7949b30993d0ea558ec42` |

## Question pill

Question navigator cell in practice / mock exams. Answered, Current (one), Upcoming, Flagged. Desktop: grid of 5 per row in a Card, gap space/8. Mobile: one horizontal row with clip content + horizontal scrolling.

| Property | Type | Values / default |
|---|---|---|
| `Number#121:89` | TEXT | `7` |
| `State` | VARIANT | Answered / Current / Upcoming / Flagged |

| Variant | Node id | Key |
|---|---|---|
| State=Answered | `121:255` | `d8b256d5acb2dc10818390b6b6844bad72548130` |
| State=Current | `121:257` | `626c35e9901119302545725218bfd6251c60e763` |
| State=Upcoming | `121:259` | `a94ed49fa717ab26b47c66ae1dc937e2a293ef2e` |
| State=Flagged | `121:261` | `93e5eee14991195efade50fa6bba98b1e0f66c7d` |

## List item

Row in a list (Today's plan tasks with checkbox; plan summary rows with Show checkbox off, Meta = "Weeks 1–4"). Checked=true marks a done task. Stack with gap space/8–12; Fill width.

| Property | Type | Values / default |
|---|---|---|
| `Title#121:94` | TEXT | `Read: Ethics, Reading 1` |
| `Meta#121:99` | TEXT | `15 min` |
| `Show checkbox#121:104` | BOOLEAN | `true` |
| `Show meta#121:109` | BOOLEAN | `true` |
| `Checked` | VARIANT | false / true |
| `State` | VARIANT | Default / Hover |

| Variant | Node id | Key |
|---|---|---|
| Checked=false, State=Default | `121:269` | `617a2c1be0986ed39ffb47ad94655863fde06434` |
| Checked=false, State=Hover | `121:276` | `a9646a958bc83d234c20b3c960b3fd5155f0d0ae` |
| Checked=true, State=Default | `121:283` | `4fef219ca14b94bf9d048dfd4583d1960eba9b5e` |
| Checked=true, State=Hover | `121:292` | `3ebb65128424eca7755874f4702795ceb9d26068` |

## Card

Container for one block of content (Continue studying, Exam countdown, Today's plan, Readiness by topic, Week schedule, Plan overview, pricing plans, Your goal, Study activity, Notifications, Subscription). Raised (Shadow/Card) on surface/page; Outlined for secondary / non-recommended items (e.g. Free and Pro + Mentor plans). Title = Heading/H3; Overline for context labels (CONTINUE STUDYING, MOST POPULAR); Meta on the right ("3 tasks · 55 min"). Content: swap `Content` to a local slot component (see "Local slot components" below). Never append children into a card instance.

| Property | Type | Values / default |
|---|---|---|
| `Title#121:114` | TEXT | `Today's plan` |
| `Overline#121:117` | TEXT | `CONTINUE STUDYING` |
| `Meta#121:120` | TEXT | `3 tasks · 55 min` |
| `Show overline#121:123` | BOOLEAN | `false` |
| `Show meta#121:126` | BOOLEAN | `true` |
| `Show header#121:129` | BOOLEAN | `true` |
| `Show content#121:132` | BOOLEAN | `true` |
| `Content#121:135` | INSTANCE_SWAP | default `121:307` (_Card slot) |
| `Style` | VARIANT | Raised / Outlined |

| Variant | Node id | Key |
|---|---|---|
| Style=Raised | `121:309` | `58a108cc20d6451527b388f0da9e09cfdd4e1374` |
| Style=Outlined | `121:317` | `8ccd7fac996872014db006d8ab88db17c691e9c8` |

_Card slot (private, default content placeholder): node `121:307`, key `207a6bcc45730c9abb6c5c92542a835d2c9bd1ae`.

### Local slot components (page Key screens)

Not library components (prefix `_`). Use them as Card → Content; create a new one (same pattern: auto layout vertical, fixed width, children Fill, only tokens and text styles) when no slot fits.

| Slot | Node id | Used in |
|---|---|---|
| `_Home / Continue studying` | `124:4` | Home: CONTINUE STUDYING card |
| `_Home / Exam countdown` | `124:21` | Home: Exam countdown (Stat L + Badge) |
| `_Home / Today's plan` | `124:27` | Home: Today's plan (List items) |
| `_Home / Readiness by topic` | `124:62` | Home: Readiness by topic (Progress ×4) |
| `_Practice / Answers` | `124:382` | Desktop practice: Choice cards + actions |
| `_Practice / Question grid` | `124:424` | Desktop practice: Question pills 5×4 |
| `_Mobile / Week schedule` | `150:409` | Mobile Study plan: day rows with Badge |
| `_Mobile / Plan overview` | `150:452` | Mobile Study plan: phases + Adjust the plan |
| `_Mobile / Plan` | `150:481` | Pricing card body (Plans, Mentor upsell): props Price, Period, Description, Feature 1–4, Show feature 4; exposed `CTA` Button (Size L) |
| `_Mobile / Activity grid` | `150:512` | Profile: Study activity heatmap |
| `_Mobile / Goal` | `150:598` | Profile: Your goal |
| `_Mobile / Plan status` | `150:617` | Profile: Plan usage + Upgrade |
| `_Mobile / Notifications` | `150:633` | Settings: rows text + Switch |
| `_Mobile / Subscription` | `150:646` | Settings: plan text + See plans |
| `_Mobile / Next exam` | `165:466` | Mock exams: next exam — Badges (duration, questions, level), description, exposed `CTA` Button Primary M |
| `_Mobile / Exam list` | `165:484` | Mock exams: exam rows with score / status Badge (Success ≥70%, Warning <70%, Accent Next, Neutral Locked) |

## Stat

Key number with a caption. Size L (Display/XL) = one hero metric per card (Exam countdown "112"). Size M (Heading/H2) = metric tiles (Time studied, Questions answered, Correct, Current streak). Keep values short: "42 h", "71%", "3 days".

| Property | Type | Values / default |
|---|---|---|
| `Value#121:138` | TEXT | `312` |
| `Label#121:141` | TEXT | `Questions answered` |
| `Size` | VARIANT | M / L |

| Variant | Node id | Key |
|---|---|---|
| Size=M | `121:333` | `d18806f2ec2c6881a6e8ef681ada61788af4b7c3` |
| Size=L | `121:336` | `d27ae38d072ab4a4356b261d36ce0f03a4a10bf0` |

## Top bar (mobile)

Mobile header, 390 × 56 in the library; in a screen set it to Fill (375 × 56 in a 375 frame — tested, no overflow), first child of the screen. Type=Brand (gradient logo + avatar) on Home and on auth/onboarding roots (Show avatar off); Type=Title (screen title + avatar) on other tab roots (Study plan, Practice, Mentor, Profile); Type=Back (Ghost M "Back" + centered Title) on nested screens (Plans, settings, auth steps, onboarding steps 2–4; Title may be empty). Exposed nested instance: `Avatar`; the Back button is the nested `Back` instance.

| Property | Type | Values / default |
|---|---|---|
| `Title#144:6` | TEXT | `Study plan` |
| `Show avatar#145:0` | BOOLEAN | `true` |
| `Type` | VARIANT | Brand / Title / Back |

| Variant | Node id | Key |
|---|---|---|
| Type=Brand | `144:294` | `e4d6dcf9e7dd6b977259798c5a6e4f0480b40eec` |
| Type=Title | `144:298` | `4e6534f9316f4bf403e3ade920cec74af59a68d8` |
| Type=Back | `144:302` | `a8ae96ec34e4c819f24cc37c743c17b62794a9ed` |

## Tab bar (mobile)

Mobile app navigation, 390 wide in the library; in a screen set it to Fill (375 in a 375 frame — tested, no overflow), last child of the screen. Active = current section: Home, Study plan, Practice, Mentor, Profile. Mapping: Mock exams → Practice; Plans & pricing and settings → Profile. Not used on auth, onboarding and practice-session screens. Children `Tab / Home` … `Tab / Profile` (_Tab item) are the prototype hotspots.

| Property | Type | Values / default |
|---|---|---|
| `Active` | VARIANT | Home / Study plan / Practice / Mentor / Profile |

| Variant | Node id | Key |
|---|---|---|
| Active=Home | `144:162` | `b686399d472ddb2ff48afa364afc82fc9216f785` |
| Active=Study plan | `144:188` | `138bf4a92e699026eabce1eaa671fa38843d15de` |
| Active=Practice | `144:214` | `0bd86e6dc5bb7d8027453b9b4dc9aff3703eaa62` |
| Active=Mentor | `144:240` | `4c36e27eacd50d42197f91b59e7c19fbdb426f81` |
| Active=Profile | `144:266` | `6968059b9d1a54c0365e639d359a27a870de206e` |

### _Tab item (private)

| Property | Type | Values / default |
|---|---|---|
| `Label#144:0` | TEXT | `Home` |
| `Icon#144:3` | INSTANCE_SWAP | default `115:216` (Nav / Home) |
| `State` | VARIANT | Default / Active |

| Variant | Node id | Key |
|---|---|---|
| State=Default | `144:153` | `515bf0436f2b7f750fed64c537795e74c5fbfb6a` |
| State=Active | `144:157` | `dc380499f7465c8ab5fbdea8626627175bccb341` |

---

## Flow / Heading

Labels of flow sections (page _service). Not used inside screens.

| Property | Type | Values / default |
|---|---|---|
| `Title#203:0` | TEXT | `A1 · Screen name` |
| `Description#203:4` | TEXT | `When: tapped “Continue”` |
| `Show description#203:8` | BOOLEAN | `true` |
| `Size` | VARIANT | Section / Lane / Screen |

| Variant | Node id | Key | Use |
|---|---|---|---|
| Size=Section | `203:3` | `cf1da531a3fcb67c41a49621ec71a94106c43ca1` | section header, width 800: Heading/H1 + Body/L |
| Size=Lane | `203:6` | `0c699505166b17624b9a30f42a7858b46ca536f4` | lane title, width = screen width, Show description off: Heading/H2 |
| Size=Screen | `203:9` | `88724c58cea883be5cc074d1ac69267154caa3e8` | screen label, width 480: Heading/H3 + "When: …" Body/M |

Notes under screens are **Alert Tone=Info**, width 320.
