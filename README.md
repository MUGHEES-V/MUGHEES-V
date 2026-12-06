<a href="https://mughees-portfolio.pages.dev"><img src="https://mughees-portfolio.pages.dev/assets/img/og.png" width="100%" alt="Mughees Ul Haq, machine learning and computer vision engineer in Lahore. Each bar is one logged run. Struck through means I killed it."></a>

I'm a machine learning engineer in Lahore, Pakistan. I build computer vision that runs in production: segmentation, keypoints, depth, and the services around the models.

I quote every number with the test set it came from, and I keep a log of all 114 experiments, including the 35 I killed.

**[Website](https://mughees-portfolio.pages.dev)** · **[All 114 runs](https://mughees-portfolio.pages.dev/runs)** · **[About me](https://mughees-portfolio.pages.dev/about)** · **[LinkedIn](https://www.linkedin.com/in/mughees-ml-engineer)**

## Selected work

The production code belongs to the clients, so these are write-ups with the numbers. Each picture opens the case study.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://mughees-portfolio.pages.dev/work/frame-segmentation"><img src="https://mughees-portfolio.pages.dev/assets/og/frame-segmentation.jpg" width="100%" alt="Face blur"></a>
<b>Blurring family photos in property listings</b><br>
Frame F1 <b>49.8 → 81.2</b> on 225 test photos. A segmentation model that outlines each framed photo with a face in it and leaves mirrors and TVs alone. In production as an ONNX model.
</td>
<td width="50%" valign="top">
<a href="https://mughees-portfolio.pages.dev/work/licence-plates"><img src="https://mughees-portfolio.pages.dev/assets/og/licence-plates.jpg" width="100%" alt="Licence plates"></a>
<b>Blurring licence plates in property photos</b><br>
Plates missed <b>39 → 4</b> out of 114, on 82 test photos. One missing argument explained most of the old detector's misses. Then a model that predicts each plate's four corners.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://mughees-portfolio.pages.dev/work/click-to-detect"><img src="https://mughees-portfolio.pages.dev/assets/og/click-to-detect.jpg" width="100%" alt="Click to detect"></a>
<b>Click a few plants, find the rest of the field</b><br>
Detection F1 about <b>0.82</b> on pea seedlings from about five clicks on a drone map. No training per field, and it runs on a laptop CPU.
</td>
<td width="50%" valign="top">
<a href="https://mughees-portfolio.pages.dev/work/fill-level"><img src="https://mughees-portfolio.pages.dev/assets/og/fill-level.jpg" width="100%" alt="Bin fill level"></a>
<b>How full is a waste bin, from one camera frame</b><br>
Mean error <b>6.37 points</b> on the first site (grouped 5-fold cross-validation, 547 crops). Corners, then depth, then a regressor. In production, one model per camera fleet.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://mughees-portfolio.pages.dev/work/seedling-count"><img src="https://mughees-portfolio.pages.dev/assets/og/seedling-count.jpg" width="100%" alt="Seedling count"></a>
<b>Counting 23,005 pea seedlings without a neural network</b><br>
<b>14 seconds</b> on a CPU for a 182-megapixel field map. A vegetation index and plain image processing found every plant, one georeferenced point each.
</td>
<td width="50%" valign="top">
<a href="https://mughees-portfolio.pages.dev/work/car-health"><img src="https://mughees-portfolio.pages.dev/assets/og/car-health.jpg" width="100%" alt="Car health"></a>
<b>Scoring a car's condition from photos</b><br>
Damage masks at mAP50 <b>0.792</b> on the CarDD test split, 6 classes. Two segmentation models and a scoring formula turn four photos into a 0 to 10 score.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://mughees-portfolio.pages.dev/work/proposal-detector"><img src="https://mughees-portfolio.pages.dev/assets/og/proposal-detector.jpg" width="100%" alt="Proposal detector"></a>
<b>Testing cheap shortcuts before an expensive training run</b><br>
<b>0 of 6</b> pass marks met. I wrote the six pass marks down before the runs. The best cheap route found 78% of objects and passed none of them. A negative result, reported as one.
</td>
<td width="50%" valign="top">
<a href="https://mughees-portfolio.pages.dev/work/scene-type"><img src="https://mughees-portfolio.pages.dev/assets/og/scene-type.jpg" width="100%" alt="Scene type"></a>
<b>Sorting photos into inside, outside and drone</b><br>
<b>98.9%</b> on a balanced holdout of 633 photos, from a model cut from 594 MB to 41 MB.
</td>
</tr>
</table>

### More

| Project | Result |
|---|---|
| [Teaching a small model to denoise like a big one](https://mughees-portfolio.pages.dev/work/denoise) | 17.9M → 5.2M parameters. The student stays within 48 to 51 dB PSNR of the teacher, with no clean training pairs. |
| [Straightening tilted property photos](https://mughees-portfolio.pages.dev/work/auto-straighten) | Validation mean error 0.684° → 0.557°. The gain came from more data, with the same model and code. |
| [Finding the four corners of a bin](https://mughees-portfolio.pages.dev/work/keypoints) | AP 0.010 → 1.000 on a new camera after a 20-epoch fine-tune. That is on 15 validation images, so the page explains why 1.000 needs a footnote. |
| [Removing objects from photos without leaving a patch](https://mughees-portfolio.pages.dev/work/magic-edit) | Pixels outside the mask stay byte-identical, checked in tests. |
| [Replacing grey skies in exterior photos](https://mughees-portfolio.pages.dev/work/sky) | Three mask stages fused by confidence. Model 324 MB → 164 MB with no visible loss. |
| [Colour correction with a lookup table made for each photo](https://mughees-portfolio.pages.dev/work/auto-boost) | The whole system is under 30 MB. |
| [One runtime for eight image enhancements](https://mughees-portfolio.pages.dev/work/platform) | Four serving targets from shared CI. Seven deployment fixes made once for all eight. |
| [AI-assisted annotation](https://mughees-portfolio.pages.dev/work/annotation) | 10,130 annotations across four projects, 1,761 larvae in one frame. |

## The run log

Every experiment behind these projects is on [one page](https://mughees-portfolio.pages.dev/runs), each with a verdict. Of 114 runs: 26 shipped, 35 killed, 32 findings, 7 replaced, 6 finished and not shipped, 5 baselines, 3 ties.

## Code on GitHub

- [defect-detection](https://github.com/MUGHEES-V/defect-detection): a casting defect classifier, from notebook to ONNX to a tested FastAPI service. On 195 test images it missed 0 of 117 defective parts, with 2 false positives.
- [local-rag-agent](https://github.com/MUGHEES-V/local-rag-agent): a question-answering service that runs on one machine. A router chooses between a direct answer, a knowledge base and web search. It routed 29 of 30 held-out questions correctly. One of its six pass marks failed, and the README shows why.
- [outreach-pipeline](https://github.com/MUGHEES-V/outreach-pipeline): ten small Python services over one SQLite database. The tests kill the run at every outside call and check that no email is sent twice.
- [obd2-esp32-reader](https://github.com/MUGHEES-V/obd2-esp32-reader): ESP32 firmware that reads engine data through an OBD-II adapter. The logic is tested on a PC against a simulated adapter. It has not run on hardware yet.

## Tools

PyTorch, ONNX Runtime, OpenCV, Ultralytics YOLO, MMPose and HRNet, DINOv3, SAM, Depth Anything, XGBoost, FastAPI, Docker, AWS Lambda and SageMaker, CVAT, pytest, GitHub Actions.

<sub>The pictures are public photos from my site. Photo credits are on its <a href="https://mughees-portfolio.pages.dev/credits">credits page</a>.</sub>
