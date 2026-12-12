# ResilienceShare V16 Online

ResilienceShare connects community hazard reports, shared shelters, accessible routes and reception in an interactive Guangming exercise.

- [Typhoon Response Exercise](ResilienceShare_Community_Studio_V16.html#/scenario-studio?view=typhoon)
- [Residents](ResilienceShare_Community_Studio_V16.html#/demo/resident/map)
- [Management](ResilienceShare_Community_Studio_V16.html#/demo/admin/response)
- [Venue operations](ResilienceShare_Community_Studio_V16.html#/demo/operator)
- [Data & Evidence](ResilienceShare_Community_Studio_V16.html#/demo/admin/data-evidence?tab=response)

## Run the exercise

Open the Typhoon Response Exercise and start it. Report the main crossing in Residents. You can select a labeled drill illustration or attach a photo and choose the hazard type. Then verify the closure in Management, confirm available venue capacity, compare and publish a plan, and return to Residents for the shelter guidance. Confirm reception in Operations and review the result in Data & Evidence. Scenario Studio also includes flood and heat simulations.

Photo triage can run on the device under HTTP(S). On a new photo, choose **Review photo on this device** to download the bundled CLIP model and runtime. The first review downloads about 100 MB. Manual reporting stays available during the review. The form labels drill illustrations and on-device model results separately. Reports, evidence and workflow state live in the browser on the device. Map details use OpenFreeMap when available, with a bundled OpenStreetMap extract as the base.

## Host or preview

Publish the contents of this directory from the repository root in GitHub Pages. Include the hidden `.nojekyll` file. The internal links use relative paths and hash routes. For a local preview, run `python3 -m http.server 8425 --bind 127.0.0.1` in this directory and open [the local preview](http://127.0.0.1:8425/).

## Credits

- 3D characters and motions by [Quaternius](https://quaternius.com/), props and vehicles by [Kenney](https://kenney.nl/assets) and [Poly Haven](https://polyhaven.com/license), CC0.
- Rendering with [Three.js](src/vendor/Three-LICENSE.txt) and techniques from [MengTo/Skills](src/vendor/MengTo-LICENSE.txt), MIT.
- Geographic data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL. Online detail via [OpenFreeMap](https://openfreemap.org/).
- [CLIP and ONNX Runtime credits](assets/response-vision/README.md). [Drill image credits](assets/drill-evidence/README.md).
