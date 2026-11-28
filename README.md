# clickandsay-ifc-example

An IFC building model viewed with [web-ifc](https://github.com/ThatOpen/engine_web-ifc) and Three.js, with the ClickAndSay feedback widget installed on it. A feedback pin on the model stores the IFC element's `GlobalId`, so a report says which wall or slab it is about, not just where on the screen it was clicked.

![A pin on the roof slab](docs/pin.png)
![After a reload the pin comes back; the card names the element](docs/pin-card.png)

Both screenshots come from a headless Chrome run of this repo. The pin sits on the roof slab; after the reload, the card shows the element's label ("Dach-2 · IfcSlab") and offers "Show me".

## Install

You need a ClickAndSay project. Sign up at [clickandsay.com](https://clickandsay.com), create a project and copy its feedback link from the dashboard. The project key is the `feedback` value in that link. In this README it is written as `YOUR_PROJECT_KEY`; this repo contains no real key.

The widget is one script tag, the same as on any site, plus the scene adapter:

```html
<!-- the scene adapter: a plain script, no build step -->
<script src="https://clickandsay.com/fx-three-adapter.js"></script>

<!-- ...your viewer code, see below... -->

<!-- the ClickAndSay widget, before </body> -->
<script src="https://clickandsay.com/client.js" defer></script>
```

It stays dormant until you open a page of your site with `?feedback=YOUR_PROJECT_KEY` on the end (the project only accepts reports from the sites you allowed in it). Then the feedback button appears.

You hand the widget your scene:

```js
requestAnimationFrame(() => FXScene.attach({ scene, camera, renderer, controls, THREE, names }));
```
Call it once the renderer, scene, camera and controls exist. `names` is optional (see below).

## How a pin stores the GlobalId

`index.html` builds one `THREE.Group` per IFC element and sets `group.name` to the element's `GlobalId`:

```js
const line = api.GetLine(id, fm.expressID);
const g = new THREE.Group(); g.name = line.GlobalId.value;
names[g.name] = line.Name.value + ' · ' + className;   // e.g. "Dach-2 · IfcSlab"
```

When someone clicks the model, the adapter raycasts into the scene and walks up from the mesh that was hit to the first named object. That name is stored in the report as `anchor.scene.id`, together with the 3D point on the surface. In this run the roof slab reported `2IxUUNUVPB6Ob$eicCfP2N`. The `names` map only changes the label shown on the pin card; the stored id is the GlobalId either way.

- The pin is re-projected from the stored 3D point, so it stays on the element when the camera orbits.
- The report also stores the camera pose. After a reload the pin comes back, and "Show me" moves the camera back to the pose the reporter had.
- The screenshot that is sent includes the rendered canvas (`docs/sent-screenshot.jpg`).

The adapter is a plain script served from clickandsay.com. It works with Three.js scenes; it is not an IFC integration. It needs the model as ordinary Three.js meshes, which is what this viewer builds. Viewers that keep their geometry in their own format (That Open Components, xeokit) were tested separately and are not covered by this example.

## What was measured

In headless Chrome (SwiftShader, 1280x900) against the live `client.js` and adapter from clickandsay.com, with the backend stubbed out, model `AC20-FZK-Haus.ifc` (83 elements):

- The pin's stored id was `2IxUUNUVPB6Ob$eicCfP2N`, the same id the viewer's own raycast returned at that point (label "Dach-2 · IfcSlab").
- After orbiting 0.7 rad the roof point moved 318 px on screen and the pin was 0 px away from it.
- After a reload the pin came back; "Show me" took the camera from 21.08 units away from the reporter's pose to 0.
- The sent screenshot's canvas region has real content (luminance std 53.3; a blank canvas reads 0).

Not tested: devices with a pixel ratio above 1, mobile, other browsers, large models.

## Run locally

No build step and no install. Serve the folder with any static server and open it:

```sh
python -m http.server 8000
# then open http://localhost:8000/?feedback=YOUR_PROJECT_KEY
```
three (0.187.0) and web-ifc (0.0.81, including its `.wasm`) are loaded from jsdelivr through an import map, and the sample model is fetched from raw.githubusercontent.com at a pinned commit, so you need a network connection. To look at your own model, use the file input under the viewer.

## Contact

- ClickAndSay: [hello@clickandsay.com](mailto:hello@clickandsay.com)
- Wild Digital Moments (the studio behind ClickAndSay): [studio@wilddigitalmoments.com](mailto:studio@wilddigitalmoments.com)

## License

The example code in this repository is MIT licensed (see `LICENSE`). The ClickAndSay service and its widget (`client.js`) are not MIT and are not part of this repository; they are loaded from [clickandsay.com](https://clickandsay.com) under that service's own terms.

The sample model `AC20-FZK-Haus.ifc` (KIT, Haus FZK) is not part of this repository. It is loaded from [ThatOpen/engine_web-ifc](https://github.com/ThatOpen/engine_web-ifc) (`tests/ifcfiles/public`), which is MPL-2.0 licensed. web-ifc is MPL-2.0 as well; three.js is MIT.
