# CFA Institute — tokens

Variables live in 3 collections: Primitives (raw palette), Theme (semantic colors, Light/Dark), Layout (spacing, radius, sizes, strokes). In layouts use only Theme colors and Layout numbers. Set the Theme mode on the root frame (Light by default, Dark via `frame.setExplicitVariableModeForCollection(themeCollection, '115:0')`). Import a variable with `figma.variables.importVariableByKeyAsync(key)`; inside the source file use `figma.variables.getVariableByIdAsync('VariableID:…')` (ids below in the "Id" column are `VariableID:` + value).

Binding: color → `figma.variables.setBoundVariableForPaint(paint, 'color', variable)` (returns a NEW paint, reassign `fills`); numbers → `node.setBoundVariable('paddingTop' | 'itemSpacing' | 'topLeftRadius' | …, variable)`.

## Primitives

Collection `VariableCollectionId:106:41` · key `600937fd520840b237d37e7c25363775e613a6cb` · mode Value (`106:0`). No scopes: never bind these directly — they are values for Theme tokens.

| Name | Value | Key |
|---|---|---|
| `gray/0` | #FFFFFF | `484ff7279e2bf1a7d49e822badd812ff7c13e8b4` |
| `gray/25` | #F7F7FB | `e9ba70bceedbc77e000c6a0decd4bda21e3c0653` |
| `gray/50` | #F0F0F5 | `c9d519c1eb545109bad6c8b8f65d09a74a638e75` |
| `gray/100` | #E8E8F0 | `56f7fc7f039b96d2e4b63481d70b34dd837ad75e` |
| `gray/200` | #CFCFDC | `49f2712a242f715e19c312d1e2891182e77a39b5` |
| `gray/300` | #B5B5C0 | `bcfb3f04a5f892f746c0e00be30187808b83f14a` |
| `gray/400` | #8A8A99 | `edccd7f890b7a6e4a35d53acb3fff45ce041df71` |
| `gray/500` | #6E6E7A | `8ab60bba397128125134198c61d2ea8ce77802a7` |
| `gray/600` | #555555 | `3a44c6c3511770b8c5ccfd93b7e8d7a0cbfe50f2` |
| `gray/700` | #3A3A48 | `a471e91f98a61a561903068e2716722cd5612f71` |
| `gray/800` | #222222 | `f2f0f238bfa96cbe2052a90d230f5e79228f7908` |
| `gray/850` | #1C1C24 | `dd5d6c15377b7169181b58935ccf1394bd9fbbdc` |
| `gray/900` | #14141B | `af5e0b553c2364ac0703b3c64e40d5eca331fb7c` |
| `gray/950` | #000000 | `15d6ec5db2ada3e47a6803886c93a5c6ee009882` |
| `pink/50` | #FFF1FA | `2f7e9e1db890705c4637c7f0367fe449dedf37a2` |
| `pink/200` | #F8B9E8 | `eec370a6d26e33da35a4bbddc8616e8c0425455f` |
| `pink/300` | #F799E0 | `6d618dc4eeced2168f7a2b74a39ef0f24e428fc5` |
| `lavender/50` | #EEF0FF | `b0c947d72e8230485b3a2b714a398967a2dfb168` |
| `lavender/100` | #D5D8F7 | `b20dae8e3f5c45cb60f2dc44a182bd0f07162859` |
| `lavender/200` | #BDB6F7 | `09b1fbc799c6230947e5926d166090e188ce762e` |
| `lavender/300` | #A89DF2 | `f01d6db191d67d9a69e1af33e707c15a81b7af61` |
| `violet/300` | #8B84F0 | `6f2e2f662a06d4a07e1127ccbf08e851edab3fa5` |
| `violet/500` | #6C63E0 | `f5a1d882adcc3b29785b68951a27cb283ecf2512` |
| `violet/600` | #5A51C9 | `546831032acba0ed9710a1b4f68af4da178b6e12` |
| `violet/700` | #4A4A8A | `9b51a6588320280cb7c26f9ec6f1c7b0f623a7b8` |
| `violet/900` | #25234A | `2d68916a4615fa913fafeb71ba145f9f75d57231` |
| `red/50` | #FDECEC | `ba9573d251a3eae38b8536e86c3049e3506bd44c` |
| `red/200` | #F5C2C0 | `d9fbf01919b11f28ebe9694c0e24675292dded9a` |
| `red/500` | #E5484D | `b595eafb2c93fc3b68305108520cfcca470a45ee` |
| `red/600` | #D92D20 | `9e9ecc0e4a75aca39870e7b2019e3c1d5ce0fbfe` |
| `red/700` | #B42318 | `184bb5ed2dcde96670b9d400a09ecebeaae3498b` |
| `red/900` | #3D1614 | `f9b481ca628e9ef5322a97d50b240d768a444a68` |
| `green/50` | #E5F6EE | `52c6e63a16ab9b93b956fc0ca94c16bfed6f2c72` |
| `green/200` | #BFE5CF | `6c1321da835d5fd2bd97bbd6db9596ff7dbf8111` |
| `green/500` | #2E9E6B | `5601c6d057ea1df972135d769ed0dc103eca5ad9` |
| `green/700` | #1F7A50 | `a9615f38d89ccb07cf3b8552cc87a34337dcd2a2` |
| `green/900` | #12301F | `2752e0adf020f313f882551311f7f5693debd3bc` |
| `amber/50` | #FEF4E6 | `dbdc569a4675b2026c686964ad831a66638c9d78` |
| `amber/200` | #F9D9A8 | `f989660e0a77bf9e4ece6d06134c60f4077b3852` |
| `amber/500` | #F2A33A | `efc3788bc30b936b81b2a83897490fe1decdac44` |
| `amber/700` | #9A5B00 | `dcec72e5b2e954384f831290b2ea643435b33952` |
| `amber/900` | #3A2808 | `2fc98141db2c0ffbe404e0689ee3ba1dc7c5fd42` |

## Theme

Collection `VariableCollectionId:106:84` · key `8aae76a7428a4f125eebf725e1da17890667a4eb` · modes Light (`106:1`), Dark (`115:0`).

| Name | Id | Light | Dark | Scopes | Key |
|---|---|---|---|---|---|
| `text/primary` | `106:85` | gray/950 | gray/0 | TEXT_FILL | `934c354a874660891c0c89aaf6c5e67ecc2c2d65` |
| `text/strong` | `106:86` | gray/800 | gray/50 | TEXT_FILL | `be7a59c749aea101655a12632fb05bda7baa7c83` |
| `text/secondary` | `106:87` | gray/600 | gray/300 | TEXT_FILL | `c9b845225811e13f3a86c3aecc5b6fbe09802dbc` |
| `text/muted` | `106:88` | gray/500 | gray/400 | TEXT_FILL | `4f8c1d11a2bb6b3b18f7222889b4efe1e047cd94` |
| `text/placeholder` | `106:89` | gray/500 | gray/400 | TEXT_FILL | `eae68a06232ca6214b2cfd770c4e58d0f23a7947` |
| `text/disabled` | `106:90` | gray/300 | gray/700 | TEXT_FILL | `cabb946b1668d80904fc34ff5b2d29c36fd52242` |
| `text/on-accent` | `106:91` | gray/0 | gray/0 | TEXT_FILL | `eda4af6d93aee06ad0f823934749886385149712` |
| `text/on-brand` | `106:92` | gray/800 | gray/800 | TEXT_FILL | `33a8c6039b4b25f8e0c92bed8af93107441e9bd1` |
| `text/link` | `106:93` | violet/500 | violet/300 | TEXT_FILL | `6e7c89d615d8c060d011dc31ede22f2e15c9b028` |
| `surface/page` | `106:94` | gray/25 | gray/950 | FRAME_FILL, SHAPE_FILL | `86d09ed4aca191edc487037066ae91f2556ff2ac` |
| `surface/card` | `106:95` | gray/0 | gray/900 | FRAME_FILL, SHAPE_FILL | `71a597be4b6e423102cfb08b931883a7d511bd5e` |
| `surface/subtle` | `106:96` | gray/50 | gray/850 | FRAME_FILL, SHAPE_FILL | `707b2b3fc4197737a9ca7ca5b03ba99d53e609dd` |
| `surface/track` | `106:97` | gray/100 | gray/700 | FRAME_FILL, SHAPE_FILL | `50abbb6282901378b909ec8e59310db96f2ccfc1` |
| `surface/accent-subtle` | `106:98` | lavender/50 | violet/900 | FRAME_FILL, SHAPE_FILL | `ccf06ffa0725132daa160d8c6bd73188c95e0545` |
| `surface/on-color` | `119:2` | gray/0 | gray/0 | FRAME_FILL, SHAPE_FILL | `04dfb3c2c166c846e702a6d57b461310f83f8dec` |
| `border/default` | `106:99` | gray/100 | gray/700 | STROKE_COLOR | `7ae7c6738f36dca52bee1ab17aeb586f3e188387` |
| `border/strong` | `106:100` | gray/200 | gray/500 | STROKE_COLOR | `4e8e2845f59fa42e596912c78ffecfd98b551c0c` |
| `border/focus` | `106:101` | lavender/300 | violet/300 | STROKE_COLOR | `10bd5318a1940acc162625953d3f442ea4def9b9` |
| `border/selected` | `106:102` | violet/500 | violet/300 | STROKE_COLOR | `c7eccf548ef0d5b0033daf9399287a6428562f0d` |
| `accent/default` | `106:103` | violet/500 | violet/300 | FRAME_FILL, SHAPE_FILL, STROKE_COLOR | `bc01adf4cc9a69727e17e1938bff4b7659ef6040` |
| `accent/hover` | `106:104` | violet/600 | lavender/300 | FRAME_FILL, SHAPE_FILL, STROKE_COLOR | `39345af514132c729fde39ba91e79e1a28f90d8c` |
| `accent/soft` | `106:105` | lavender/200 | violet/600 | FRAME_FILL, SHAPE_FILL, STROKE_COLOR | `3571839db6a870f9de0b6b2c26026b05fb380dd8` |
| `brand/gradient-start` | `106:106` | pink/200 | pink/200 | FRAME_FILL, SHAPE_FILL, STROKE_COLOR | `8259d5200d52bfcb9cb7de0c3b972f27a94e9509` |
| `brand/gradient-end` | `106:107` | lavender/200 | lavender/200 | FRAME_FILL, SHAPE_FILL, STROKE_COLOR | `edab59c894cc0c822cad37a0a711bb98670d2e3d` |
| `brand/glow` | `106:108` | pink/300 | pink/300 | EFFECT_COLOR | `4d3628773bb12795cd0f731c624938435e71cfa5` |
| `icon/default` | `106:109` | gray/600 | gray/300 | SHAPE_FILL, TEXT_FILL, STROKE_COLOR | `2c3c8e32058a0083e4b1199c92afdcef16d2dfe5` |
| `icon/muted` | `106:110` | gray/400 | gray/500 | SHAPE_FILL, TEXT_FILL, STROKE_COLOR | `6650fb19d2e2017f86740dee5cb909d14b18c9a4` |
| `icon/accent` | `106:111` | violet/500 | violet/300 | SHAPE_FILL, TEXT_FILL, STROKE_COLOR | `c5c265ccf871b56b712c15be727307b4e7b6c791` |
| `status/error/fg` | `106:112` | red/700 | red/200 | SHAPE_FILL, TEXT_FILL, STROKE_COLOR | `0832b051ef59bc8a5aff8c303d291c6305570b4f` |
| `status/error/bg` | `106:113` | red/50 | red/900 | FRAME_FILL, SHAPE_FILL | `a840dc542f47f8f3b43335b3caadcb5f2794b98c` |
| `status/error/border` | `106:114` | red/500 | red/500 | STROKE_COLOR | `87b9f346d4a97be868950dac71b30f4210fce1e2` |
| `status/success/fg` | `106:115` | green/700 | green/200 | SHAPE_FILL, TEXT_FILL, STROKE_COLOR | `99a759564217710208bf375774acd6cf91b5cdaa` |
| `status/success/bg` | `106:116` | green/50 | green/900 | FRAME_FILL, SHAPE_FILL | `2ce6bd96926c06e48787b064b807b09a99d58be3` |
| `status/success/border` | `106:117` | green/500 | green/500 | FRAME_FILL, SHAPE_FILL, STROKE_COLOR | `3c8bb5e5fff980d354b73db42419a17eb25ee28b` |
| `status/warning/fg` | `106:118` | amber/700 | amber/200 | SHAPE_FILL, TEXT_FILL, STROKE_COLOR | `42c4059bbc2f9dac2bbdeac950db41fb9015b842` |
| `status/warning/bg` | `106:119` | amber/50 | amber/900 | FRAME_FILL, SHAPE_FILL | `c304f9b81a567dc34a5517bae33f11ae18be4b56` |
| `status/warning/border` | `106:120` | amber/500 | amber/500 | FRAME_FILL, SHAPE_FILL, STROKE_COLOR | `7b1a63204f2915b6f19356da3c0afe559b41972d` |
| `status/info/fg` | `106:121` | violet/700 | lavender/100 | SHAPE_FILL, TEXT_FILL, STROKE_COLOR | `356b15343590e5d509c595d8c38a2387659bac2d` |
| `status/info/bg` | `106:122` | lavender/50 | violet/900 | FRAME_FILL, SHAPE_FILL | `72bdb4108ccdfa151af43458fa5202c74ceff4bc` |
| `status/info/border` | `106:123` | lavender/100 | violet/700 | STROKE_COLOR | `34470e07fe5fb7134e51f50dc1a477519efc7f47` |

## Layout

Collection `VariableCollectionId:106:124` · key `fcd2278e10384f23e3ed2c72a4a56acb49996136` · mode Value (`106:2`).

| Name | Id | Value | Scopes | Key |
|---|---|---|---|---|
| `space/0` | `106:125` | 0 | GAP | `6d674490132eebf4fb1186645e5f6de934b5aadd` |
| `space/2` | `106:126` | 2 | GAP | `d0c4e558aed92577eef55c7dfcc9dd79a9efbbd6` |
| `space/4` | `106:127` | 4 | GAP | `e4a1bac62b043de9a426a2f585a31f67d3303ac8` |
| `space/8` | `106:128` | 8 | GAP | `9a90280824426e0ab2c5379296cec3370dcbfd8b` |
| `space/12` | `106:129` | 12 | GAP | `b372124e9deb00625c54cf167583fe845f899171` |
| `space/16` | `106:130` | 16 | GAP | `ed2c7b7ba78119bb87f90ba50645a76196504594` |
| `space/20` | `106:131` | 20 | GAP | `31bfa4e0a020f0b4606e6cd4d2b37f15a938e5d8` |
| `space/24` | `106:132` | 24 | GAP | `68394ef66ba8f2f73beeabbbc8115da3666e13cf` |
| `space/32` | `106:133` | 32 | GAP | `ea723f2f82f6af1973d4a7eeac1389f8f08f5410` |
| `space/40` | `106:134` | 40 | GAP | `6d2dc72e9832fe214c95cd7ed7e379269e049a59` |
| `space/48` | `106:135` | 48 | GAP | `65a99fc85c8702721dc7eb9319c76970bb07d08a` |
| `space/64` | `106:136` | 64 | GAP | `fef03bc27b85d4b7dd2a9142d30a4441508eadf4` |
| `radius/xs` | `106:137` | 6 | CORNER_RADIUS | `7f45a205ea7837593e9ce49f796a5d4d3ca5613d` |
| `radius/sm` | `106:138` | 8 | CORNER_RADIUS | `ce6267c159e658d0f11dbcb466fd968b2a19d008` |
| `radius/md` | `106:139` | 12 | CORNER_RADIUS | `d64a4b2947b21a80fa5a269cddf2bccc9d3a712e` |
| `radius/lg` | `106:140` | 16 | CORNER_RADIUS | `e7f49aaec03643d1813f7ae46f57e245225248d3` |
| `radius/xl` | `106:141` | 20 | CORNER_RADIUS | `e2b0619fb436a99480815ca2ab396005346af5fb` |
| `radius/full` | `106:142` | 999 | CORNER_RADIUS | `9e448049fa6e7ee07c95670bb2bc530df23a19fc` |
| `size/control-s` | `106:143` | 32 | WIDTH_HEIGHT | `2089900cf94bb12c1006cee288c10a7d868f503e` |
| `size/control-m` | `106:144` | 40 | WIDTH_HEIGHT | `bd2b839d1a1e88023a81fa768bde5d1256f184f4` |
| `size/control-l` | `106:145` | 56 | WIDTH_HEIGHT | `dd271ea6a8d1c8779a3e88d3ef4bcc4d9bc9d505` |
| `size/icon-s` | `106:146` | 16 | WIDTH_HEIGHT | `71b867f1e784e9fa07ad94778f3a34242d11ea59` |
| `size/icon-m` | `106:147` | 20 | WIDTH_HEIGHT | `611d059c6076415e4db025cbbd799c51b2a46d42` |
| `size/icon-l` | `106:148` | 24 | WIDTH_HEIGHT | `a7e92362c75962621831216efab716275ed76ce6` |
| `stroke/default` | `106:149` | 1 | STROKE_FLOAT | `9a158093d64c021fba2939b036112842a2be744d` |
| `stroke/strong` | `106:150` | 2 | STROKE_FLOAT | `fa19139e517a17f6d1687107925250b26eacd1cb` |

## Text styles

Font: **Nunito** only (styles "Bold", "Medium"). Apply with `await text.setTextStyleIdAsync(id)`; import in other files with `figma.importStyleByKeyAsync(key)`. Text color is a separate Theme `text/*` binding.

| Style | Id | Font | Size / line | Tracking | Use | Key |
|---|---|---|---|---|---|---|
| Display/XL | `S:badb0f81371cdb6189930d000d3f9617a2e2926a,` | Nunito Bold | 64 / 72 | -1 | Hero numbers: exam countdown, session score | `badb0f81371cdb6189930d000d3f9617a2e2926a` |
| Heading/H1 | `S:457d5edd7ecd54493142227e43a1d555d713f7bc,` | Nunito Bold | 32 / 40 | -0.5 | Page title on desktop, prices in pricing cards | `457d5edd7ecd54493142227e43a1d555d713f7bc` |
| Heading/H2 | `S:c6f975755f72a8115fbe5e3af0b089f07c9ba1c1,` | Nunito Bold | 26 / 32 | -0.25 | Form / screen title (mobile screen title), stat values | `c6f975755f72a8115fbe5e3af0b089f07c9ba1c1` |
| Heading/H3 | `S:87406f0c4f6ff27c226906c7d8d48f39bace8e55,` | Nunito Bold | 20 / 28 | 0 | Card and section titles, logo, Top bar title | `87406f0c4f6ff27c226906c7d8d48f39bace8e55` |
| Body/L | `S:e6bf875c2b82e2363fa1762385f3a46d69805232,` | Nunito Medium | 16 / 24 | 0 | Subtitles, input values, reading text | `e6bf875c2b82e2363fa1762385f3a46d69805232` |
| Body/M | `S:d1cd506eaf83dac4d73bab010d284d9cb6bc68cc,` | Nunito Medium | 14 / 20 | 0 | Secondary text, descriptions, list rows | `d1cd506eaf83dac4d73bab010d284d9cb6bc68cc` |
| Label/L | `S:6c2e2711512b92492e2c247e1ee61fb35b01ee8e,` | Nunito Bold | 18 / 24 | 0 | Large button labels, question text | `6c2e2711512b92492e2c247e1ee61fb35b01ee8e` |
| Label/M | `S:3e3a48a85dd123964911b70235166f1fadfa4526,` | Nunito Bold | 14 / 20 | 0 | Field labels, nav, M buttons, tabs, list titles | `3e3a48a85dd123964911b70235166f1fadfa4526` |
| Caption | `S:39ad29daac0f648377afdc54ac9b169809deacff,` | Nunito Medium | 12 / 16 | 0.2 | Meta, helper text, overlines, badges, copyright | `39ad29daac0f648377afdc54ac9b169809deacff` |

## Effect styles

Apply with `await node.setEffectStyleIdAsync(id)`.

| Style | Id | Effect | Use | Key |
|---|---|---|---|---|
| Shadow/Card | `S:b56ea38351639107532562e783097e3193eb1bcd,` | drop shadow 0,4 blur 24 | Cards, stat tiles, inputs, secondary buttons | `b56ea38351639107532562e783097e3193eb1bcd` |
| Shadow/Brand | `S:a1ed1aa77442c3266be0a449dbd5dd83afeecbbc,` | drop shadow 0,8 blur 20 (brand/glow) | Glow under the Primary (gradient) button only | `a1ed1aa77442c3266be0a449dbd5dd83afeecbbc` |
| Focus/Ring | `S:93891295406738a70abfc8a45ea5c0cabf967a1e,` | spread 4 | Keyboard focus ring (on top of the control's own effect) | `93891295406738a70abfc8a45ea5c0cabf967a1e` |

## Paint styles

| Style | Id | Use | Key |
|---|---|---|---|
| brand/gradient | `S:1f2d8a798c59be43d22cf4f5095e93ca84d87ce7,` | Pink → lavender gradient (stops bound to brand/gradient-start/end). Primary button, checked checkbox, switch on, avatar, **logo text** (`setFillStyleIdAsync`). Not for backgrounds of whole screens. | `1f2d8a798c59be43d22cf4f5095e93ca84d87ce7` |
