# Arrows in flow sections

`figma.createConnector` is not available in a Design file. The only way to get an arrow is to clone a connector that already lives in the file: the sample pasted from the FigJam diagram onto page **_service**, section "Arrow sample". Never draw arrows from lines or vectors.

## Rules

- One forward transition = one arrow. Its label is the same as on the FigJam arrow; through a diamond, add the branch: “tapped “Check answer” · correct”. Returns, loops and second-and-later alternative states get a note instead (SKILL.md rules 14–15).
- From the right edge of a screen to the left edge of the next one. With a theme pair: from the **Light** (right) screen to the **Dark** (left) screen of the next pair.
- Moving to another row: a vertical arrow Light → Light between pairs standing at the same x, `BOTTOM` → `TOP` (or `TOP` → `BOTTOM` when the target row is above).
- Line `STRAIGHT`, stroke weight 4, arrow head only at the end (`ARROW_LINES`), start `NONE`.
- Color: Theme `accent/default` (`VariableID:106:103`) — visible on the section background and on both Light and Dark screens. Label: Nunito Medium, `text/secondary`.
- An arrow never goes through a screen. A diagonal across a row means the screens are in the wrong place: move them first.
- Layer name: `Arrow · <label>`. A clone keeps the sample's name — always rename it.
- Arrows are children of the flow section, never of a screen frame.

## Recipe

```js
// sample: the FigJam connector pasted onto page _service
const service = figma.root.children.find(p => p.name === '_service');
await service.loadAsync();
const src = service.findAllWithCriteria({ types: ['CONNECTOR'] })
  .find(c => c.parent.name === 'Arrow sample');   // sample id 201:1866
if (!src) throw new Error('No arrow sample: paste one connector from FigJam onto page _service');

const accent = await figma.variables.getVariableByIdAsync('VariableID:106:103');        // accent/default
const textSecondary = await figma.variables.getVariableByIdAsync('VariableID:106:87');  // text/secondary
const paint = v => figma.variables.setBoundVariableForPaint(
  { type: 'SOLID', color: { r: 0, g: 0, b: 0 } }, 'color', v);

async function arrow(section, from, to, label, vertical = false) {
  const a = src.clone();
  section.appendChild(a);
  // line type FIRST: setting it after the endpoints resets both magnets to CENTER
  a.connectorLineType = 'STRAIGHT';
  a.connectorStart = { endpointNodeId: from.id, magnet: vertical ? 'BOTTOM' : 'RIGHT' };
  a.connectorEnd   = { endpointNodeId: to.id,   magnet: vertical ? 'TOP' : 'LEFT' };
  a.connectorStartStrokeCap = 'NONE';
  a.connectorEndStrokeCap = 'ARROW_LINES';
  a.strokeWeight = 4;
  a.strokes = [paint(accent)];
  if (label) {
    // the FigJam sample label is Inter: switch it to Nunito (one font in CFA)
    await figma.loadFontAsync(a.text.fontName);
    await figma.loadFontAsync({ family: 'Nunito', style: 'Medium' });
    a.text.fontName = { family: 'Nunito', style: 'Medium' };
    a.text.characters = label;
    a.text.fills = [paint(textSecondary)];
  }
  a.name = 'Arrow · ' + (label || 'auto');
  return a;
}
// usage: await arrow(section, lightA1, darkA2, 'tapped “Start”');
//        await arrow(section, lightA3, lightB1, 'tapped “Pay”', true);
```

## Traps

- Set `connectorLineType` **before** `connectorStart` / `connectorEnd`. Set after, it silently resets both magnets to `CENTER`: horizontal arrows then start inside the screens and vertical ones go diagonal.
- A vertical arrow is straight only if the target pair stands exactly under the source pair (same x). Connect Light to Light.
- The sample's label is Inter (FigJam default). Every clone must get Nunito, or the section breaks rule 4.
- `a.text` is a text sublayer: no text styles (`setTextStyleIdAsync` does not exist on it) — set `fontName` and bind `fills` instead.
- Deleting a screen deletes the arrows attached to it. Re-bind first (`connectorStart` / `connectorEnd` to the new screen), then delete the old one.
- Cloning a screen does not clone its arrows; add them after the layout is final.
- The sample on _service is the source for every future section: never move it into a section or delete it.
