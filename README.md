<a href="https://mugheesulhaq.online"><img src="https://mugheesulhaq.online/assets/img/og.png" width="100%" alt="Mughees Ul Haq, machine learning and computer vision engineer in Lahore. Each bar is one logged run. Struck through means I killed it."></a>

I'm a machine learning engineer in Lahore, Pakistan. I build computer vision that runs in production: segmentation, keypoints, depth, and the services around the models.

I quote every number with the test set it came from, and I keep a log of all 114 experiments, including the 35 I killed.

**[Website](https://mugheesulhaq.online)** · **[All 114 runs](https://mugheesulhaq.online/runs.html)** · **[About me](https://mugheesulhaq.online/about.html)** · **[LinkedIn](https://www.linkedin.com/in/mughees-ml-engineer)**

## Selected work

The production code belongs to the clients, so these are write-ups with the numbers. Each picture opens the case study.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://mugheesulhaq.online/work/frame-segmentation.html"><img src="https://mugheesulhaq.online/assets/og/frame-segmentation.jpg" width="100%" alt="Face blur"></a>
<b>Blurring family photos in property listings</b><br>
Frame F1 <b>49.8 → 81.2</b> on 225 test photos. A segmentation model that outlines each framed photo with a face in it and leaves mirrors and TVs alone. In production as an ONNX model.
</td>
<td width="50%" valign="top">
<a href="https://mugheesulhaq.online/work/licence-plates.html"><img src="https://mugheesulhaq.online/assets/og/licence-plates.jpg" width="100%" alt="Licence plates"></a>
<b>Blurring licence plates in property photos</b><br>
Plates missed <b>39 → 4</b> out of 114, on 82 test photos. One missing argument explained most of the old detector's misses. Then a model that predicts each plate's four corners.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://mugheesulhaq.online/work/click-to-detect.html"><img src="https://mugheesulhaq.online/assets/og/click-to-detect.jpg" width="100%" alt="Click to detect"></a>
<b>Click a few plants, find the rest of the field</b><br>
Detection F1 about <b>0.82</b> on pea seedlings from about five clicks on a drone map. No training per field, and it runs on a laptop CPU.
</td>
<td width="50%" valign="top">
<a href="https://mugheesulhaq.online/work/fill-level.html"><img src="https://mugheesulhaq.online/assets/og/fill-level.jpg" width="100%" alt="Bin fill level"></a>
<b>How full is a waste bin, from one camera frame</b><br>
Mean error <b>6.37 points</b> on the first site (grouped 5-fold cross-validation, 547 crops). Corners, then depth, then a regressor. In production, one model per camera fleet.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://mugheesulhaq.online/work/seedling-count.html"><img src="https://mugheesulhaq.online/assets/og/seedling-count.jpg" width="100%" alt="Seedling count"></a>
<b>Counting 23,005 pea seedlings without a neural network</b><br>
<b>14 seconds</b> on a CPU for a 182-megapixel field map. A vegetation index and plain image processing found every plant, one georeferenced point each.
</td>
<td width="50%" valign="top">
<a href="https://mugheesulhaq.online/work/car-health.html"><img src="https://mugheesulhaq.online/assets/og/car-health.jpg" width="100%" alt="Car health"></a>
<b>Scoring a car's condition from photos</b><br>
Damage masks at mAP50 <b>0.792</b> on the CarDD test split, 6 classes. Two segmentation models and a scoring formula turn four photos into a 0 to 10 score.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://mugheesulhaq.online/work/proposal-detector.html"><img src="https://mugheesulhaq.online/assets/og/proposal-detector.jpg" width="100%" alt="Proposal detector"></a>
<b>Testing cheap shortcuts before an expensive training run</b><br>
<b>0 of 6</b> pass marks met. I wrote the six pass marks down before the runs. The best cheap route found 78% of objects and passed none of them. A negative result, reported as one.
</td>
<td width="50%" valign="top">
<a href="https://mugheesulhaq.online/work/scene-type.html"><img src="https://mugheesulhaq.online/assets/og/scene-type.jpg" width="100%" alt="Scene type"></a>
<b>Sorting photos into inside, outside and drone</b><br>
<b>98.9%</b> on a balanced holdout of 633 photos, from a model cut from 594 MB to 41 MB.
</td>
</tr>
</table>

### More

| Project | Result |
|---|---|
| [Teaching a small model to denoise like a big one](https://mugheesulhaq.online/work/denoise.html) | 17.9M → 5.2M parameters. The student stays within 48 to 51 dB PSNR of the teacher, with no clean training pairs. |
| [Straightening tilted property photos](https://mugheesulhaq.online/work/auto-straighten.html) | Validation mean error 0.684° → 0.557°. The gain came from more data, with the same model and code. |
| [Finding the four corners of a bin](https://mugheesulhaq.online/work/keypoints.html) | AP 0.010 → 1.000 on a new camera after a 20-epoch fine-tune. That is on 15 validation images, so the page explains why 1.000 needs a footnote. |
| [Removing objects from photos without leaving a patch](https://mugheesulhaq.online/work/magic-edit.html) | Pixels outside the mask stay byte-identical, checked in tests. |
| [Replacing grey skies in exterior photos](https://mugheesulhaq.online/work/sky.html) | Three mask stages fused by confidence. Model 324 MB → 164 MB with no visible loss. |
| [Colour correction with a lookup table made for each photo](https://mugheesulhaq.online/work/auto-boost.html) | The whole system is under 30 MB. |
| [One runtime for eight image enhancements](https://mugheesulhaq.online/work/platform.html) | Four serving targets from shared CI. Seven deployment fixes made once for all eight. |
| [AI-assisted annotation](https://mugheesulhaq.online/work/annotation.html) | 10,130 annotations across four projects, 1,761 larvae in one frame. |

## The run log

Every experiment behind these projects is on [one page](https://mugheesulhaq.online/runs.html), each with a verdict. Of 114 runs: 26 shipped, 35 killed, 32 findings, 7 replaced, 6 finished and not shipped, 5 baselines, 3 ties.

## Code on GitHub

<table>
<tr>
<td width="50%" valign="top">
<a href="https://mughees-v.github.io/tiny-neural-field/"><img src="https://raw.githubusercontent.com/MUGHEES-V/tiny-neural-field/main/media/training.gif" width="100%" alt="A painting on the left, and on the right the network's picture of it, going from grey noise to a close copy in 3,000 steps"></a>
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/MUGHEES-V/tiny-neural-field">tiny-neural-field</a></b><br>
A neural network that learns a picture while you watch, in your browser tab. Plain JavaScript in one file, with the backward pass and the Adam optimiser written by hand. No library and no server.<br><br>
<b>38.6 dB</b> PSNR on a 256 × 256 painting after 3,000 training steps. The tests check the gradient against finite differences, and a script breaks the code 21 ways to prove the tests notice.<br><br>
<b><a href="https://mughees-v.github.io/tiny-neural-field/">Open the live demo</a></b>: drop in your own picture, or push the learning rate until it breaks.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MUGHEES-V/exg-plant-counter"><img src="https://raw.githubusercontent.com/MUGHEES-V/exg-plant-counter/main/media/works.jpg" width="100%" alt="Young sugar beet plants in rows on bare soil, seen from a drone, each marked with one red dot"></a>
<sub>Picture: a cut-out from the UAVmulticrop dataset (David et al. 2021, CC BY 4.0) with my detections drawn on it.</sub>
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/MUGHEES-V/exg-plant-counter">exg-plant-counter</a></b><br>
Counts crop plants in drone pictures with a vegetation index and plain image processing. No network and nothing to train. It writes points for a GIS and for an annotation tool.<br><br>
<b>F1 0.955 to 0.986</b> on the five best of 11 held-out sessions of a public dataset, with the count within 6%. Settings were frozen in a commit before the held-out sessions were run once, and the page shows every session, including the ones where touching plants defeat the method.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MUGHEES-V/click-to-detect"><img src="https://raw.githubusercontent.com/MUGHEES-V/click-to-detect/main/media/works.jpg" width="100%" alt="Rows of sugar beet seen from a drone, each plant in a white box with a red dot on it, and two yellow rings where the user clicked"></a>
<sub>Picture: a cut-out from the UAVmulticrop dataset (David et al. 2021, CC BY 4.0) with the clicks, my detections and the dataset's boxes drawn on it.</sub>
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/MUGHEES-V/click-to-detect">click-to-detect</a></b><br>
Click five plants in a drone picture and it marks the rest. A frozen DINOv2 model describes the picture once, and a tiny classifier is fitted on the clicks in under a second. Nothing is trained per field and it needs no GPU.<br><br>
<b>F1 0.955 to 0.990</b> from five clicks on the five best of 11 held-out sessions of a public dataset, including large sugar beet that the index method above misses. Settings were frozen in a commit before the held-out sessions were run once, and the page shows every session, including the maize where it falls short.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MUGHEES-V/inpaint-compositor"><img src="https://raw.githubusercontent.com/MUGHEES-V/inpaint-compositor/main/media/demo_room-a.jpg" width="100%" alt="A dining table with a vase of flowers outlined in yellow, then the same corner of the room with the vase removed twice: the old way and with my pipeline"></a>
<sub>Picture: cut from "Interior, Duncan House, Polymath Park, Acme, PA" by w_lemay (CC BY-SA 2.0), with my edits and labels; the picture stays under that licence.</sub>
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/MUGHEES-V/inpaint-compositor">inpaint-compositor</a></b><br>
Brush over an object and a model fills the hole. This is everything around the model: a full-resolution crop, colour correction from a ring outside the hole, and a Poisson blend, so the edit does not show as a patch. It works with any inpainting model.<br><br>
<b>0 pixels changed</b> outside the hole in 180 of 180 test cases on ten photos of 10 to 24.5 megapixels, where the usual soft-edged paste changed a median of 10,627. The fill was closer to the truth in all 180. The README also tells how a second look caught a flattering bug in my own seam figure before I published it.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MUGHEES-V/sky-mask-fusion"><img src="https://raw.githubusercontent.com/MUGHEES-V/sky-mask-fusion/main/media/replaced.jpg" width="100%" alt="Two photos of a castellated house under a grey sky, the sky mask of each, and the same photos with a blue sky"></a>
<sub>Picture: from two photos of Arbury Hall by Elliott Brown (CC BY-SA 2.0), with my masks, a sky by W.carter (CC0) and labels; the picture stays under that licence.</sub>
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/MUGHEES-V/sky-mask-fusion">sky-mask-fusion</a></b><br>
A new sky behind a photo of a house. A sky network that sees the whole photo is joined with a colour model fitted to that one photo, and the colour model is trusted only where the network agrees. So the twigs come back and the windows do not turn into sky.<br><br>
On 845 held-out pictures the rule cuts those with a visible window error <b>from 76 to 5</b>. The mask error around fine branches falls from 0.23 to 0.09. Four of six pass marks were met, and the README explains the two misses.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MUGHEES-V/label-first-pass"><img src="https://raw.githubusercontent.com/MUGHEES-V/label-first-pass/main/media/first_pass.jpg" width="100%" alt="Larvae in a glass cup, each outlined in magenta or cyan by species, with red boxes where a larva was missed"></a>
<sub>Picture: a crop of a COYL-1 test photo (Dandrifosse et al. 2026, CC BY 4.0) with my outlines drawn on it.</sub>
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/MUGHEES-V/label-first-pass">label-first-pass</a></b><br>
A first pass for image labelling. Hundreds of larvae in a cup are outlined with plain image processing, each is named by its colour, and the result is written as COCO and CVAT files, with a count of the corrections a reviewer still has to make.<br><br>
<b>F1 0.756</b> on 26 held-out photos (4,268 larvae), against 0.192 for a threshold baseline, and 0.798 on 40 photos from other rooms and phones, at 0.07 s a photo on the processor. Three of five pass marks were met. On crowded dishes, touching larvae still leave corrections equal to 70% of the true count, and the README shows where they come from.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MUGHEES-V/plate-corners"><img src="https://raw.githubusercontent.com/MUGHEES-V/plate-corners/main/media/working_rear.jpg" width="100%" alt="A small white car seen from behind in a car park, its green number plate blurred and outlined in green by the model"></a>
<sub>Picture: "Wuling Hongguang Mini EV rear, Dongguan" by メイド理世 (Wikimedia Commons, CC BY-SA 4.0), shrunk, with the model's blur and outline; the picture stays under that licence.</sub>
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/MUGHEES-V/plate-corners">plate-corners</a></b><br>
Finds car number plates as four corners and blurs them. A small network in plain PyTorch, trained from random weights on a public dataset, and run through ONNX Runtime on the processor in 25 ms for a 1280 × 720 photo. The trained model is in the release.<br><br>
<b>96.5%</b> of plates found on 5,006 held-out CCPD2020 photos, at 97.6% precision. Growing the blur by half a plate's height takes the plates fully covered from 9.9% to 98.2%. Six of ten pass marks were met. It has seen only green Chinese plates and finds none from other countries, and the README says so first.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MUGHEES-V/denoise-distill"><img src="https://raw.githubusercontent.com/MUGHEES-V/denoise-distill/main/media/sidd.jpg" width="100%" alt="Two noisy smartphone blocks, then the large network's answer, the small network's answer and the clean block"></a>
<sub>Picture: two validation blocks of SIDD (Abdelhamed, Lin and Brown 2018, MIT licence): noisy, teacher, student, clean.</sub>
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/MUGHEES-V/denoise-distill">denoise-distill</a></b><br>
A large denoiser (SCUNet, 17.9M parameters) teaches a network of plain convolutions nine times smaller, and the clean pictures are never used in training. The small one runs on the processor in overlapping tiles and dithers before the 8-bit output.<br><br>
<b>0.16 dB</b> behind the teacher on 1,280 held-out SIDD smartphone blocks (34.94 against 35.10 dB), and 29 times faster on a 1920 × 1080 photo. Five of seven pass marks were met as first written. On noise it was not taught with, it removes detail too, and the README leads its limits with that.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MUGHEES-V/photo-straighten"><img src="https://raw.githubusercontent.com/MUGHEES-V/photo-straighten/main/media/works.jpg" width="100%" alt="A kitchen, a country house and a bedroom, each tilted by a known angle and then turned level by the model, with the angle it read"></a>
<sub>Picture: from photos by Jeremy Levine (CC BY 2.0), Elliott Brown and w_lemay (CC BY-SA 2.0), turned and cut; the picture stays under CC BY-SA 2.0.</sub>
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/MUGHEES-V/photo-straighten">photo-straighten</a></b><br>
Reads how many degrees a photo of a building or a room is tilted, from −25 to +25, and turns it level with the largest crop that has no empty corner. DINOv2 with a head of angle bins; through ONNX Runtime on the processor, the network reads the tilt in about 40 ms.<br><br>
<b>0.55°</b> mean error on 2,000 held-out photos from the training source, 86.5% of them within 1°. On photos from other sources it is much weaker: on York Urban a line detector with no training beat it (0.84° against 1.61°), and more training photos made that worse. Three of nine pass marks were met, and the README shows all nine.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MUGHEES-V/adaptive-lut"><img src="https://raw.githubusercontent.com/MUGHEES-V/adaptive-lut/main/media/before-after.jpg" width="100%" alt="A dining room, a house and a kitchen: a dull stand-in input, the picture after the predicted table, and the published photo"></a>
<sub>Picture: from photos by w_lemay (CC BY-SA 2.0) and Jeremy Levine (CC BY 2.0), dulled as stand-ins and corrected; the picture stays under CC BY-SA 2.0.</sub>
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/MUGHEES-V/adaptive-lut">adaptive-lut</a></b><br>
Colour and exposure correction with a 3D lookup table that a small network predicts for each photo, after Zeng et al., written from scratch: the trilinear interpolation, the tables, the training, signed strength controls and a banding score.<br><br>
<b>+5.7 dB</b> over the untouched input on 498 held-out FiveK pictures (23.50 dB), and +2.3 dB over a single learned table. Twelve of fourteen pass marks were met. The two misses are the shadow limit meant to stop banding, and the README shows the picture where it makes things worse.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MUGHEES-V/scene-router"><img src="https://raw.githubusercontent.com/MUGHEES-V/scene-router/main/media/works.jpg" width="100%" alt="Six public photos, two rooms, two houses and two aerial views of a town, each with the small network's answer written under it"></a>
<sub>Picture: from photos by Jeremy Levine (CC BY 2.0), w_lemay (CC BY-SA 2.0), Redideo (photo by Drone Company San Diego) and Lectrician2 (CC BY-SA 4.0); the picture stays under CC BY-SA.</sub>
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/MUGHEES-V/scene-router">scene-router</a></b><br>
Says whether a photo was taken inside, outside at ground level, or from a drone. A 16 MB EfficientNet-B0 learns from a frozen DINOv2 ViT-L teacher, runs from ONNX on the processor (4 ms for the network), and answers "not sure" below a threshold set on tuning photos.<br><br>
<b>95.4%</b> on 3,000 held-out photos from its training sources, and 95 to 98% on inside and outside photos from SUN397 and MIT Indoor 67. Two of nine pass marks were met. The README leads with the big miss: on 100 low drone frames of two buildings from another source it gets 25 right, and zero-shot CLIP does better.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://mughees-v.github.io/run-log/"><img src="https://raw.githubusercontent.com/MUGHEES-V/run-log/main/media/page.png" width="100%" alt="A page headed Experiments: 114 runs logged, 35 killed, 26 shipped, with one small square per run in a row per project"></a>
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/MUGHEES-V/run-log">run-log</a></b><br>
Every training run and experiment I logged, each with a verdict, and the small tool that turns the log into one page. No dependencies.<br><br>
<b>114 runs</b> across 12 projects: 26 shipped and 35 killed, with the reason written next to each.<br><br>
<b><a href="https://mughees-v.github.io/run-log/">Open the log</a></b> and filter by project or by verdict.
</td>
</tr>
</table>

- [eval-gates](https://github.com/MUGHEES-V/eval-gates): pass marks for an evaluation, written and sealed before the run. It prints a verdict per mark, fails the build on a miss, and refuses to give a verdict if the marks were edited afterwards. 186 tests, and a script that breaks the code 42 ways to prove the tests notice.
- [enhancement-runtime](https://github.com/MUGHEES-V/enhancement-runtime): a template for running several image enhancements behind one runtime, so validation, errors and deployment are written once. Three serving shapes share one runner. CI builds the Docker image and sends it a real request.
- [defect-detection](https://github.com/MUGHEES-V/defect-detection): a casting defect classifier, from notebook to ONNX to a tested FastAPI service. On 195 test images it missed 0 of 117 defective parts, with 2 false positives.
- [local-rag-agent](https://github.com/MUGHEES-V/local-rag-agent): a question-answering service that runs on one machine. A router chooses between a direct answer, a knowledge base and web search. It routed 29 of 30 held-out questions correctly. One of its six pass marks failed, and the README shows why.
- [outreach-pipeline](https://github.com/MUGHEES-V/outreach-pipeline): ten small Python services over one SQLite database. The tests kill the run at every outside call and check that no email is sent twice.
- [obd2-esp32-reader](https://github.com/MUGHEES-V/obd2-esp32-reader): ESP32 firmware that reads engine data through an OBD-II adapter. The logic is tested on a PC against a simulated adapter. It has not run on hardware yet.

## Tools

PyTorch, ONNX Runtime, OpenCV, Ultralytics YOLO, MMPose and HRNet, DINOv3, SAM, Depth Anything, XGBoost, FastAPI, Docker, AWS Lambda and SageMaker, CVAT, pytest, GitHub Actions.

<sub>The pictures are public photos from my site. Photo credits are on its <a href="https://mugheesulhaq.online/credits.html">credits page</a>.</sub>
