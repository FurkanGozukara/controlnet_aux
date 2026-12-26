<!-- SECOURSES:START -->
<div align="center">

# controlnet_aux: ControlNet Preprocessors as a Python Package

**A pip package with the ControlNet annotators, so Python code can make pose, depth, edge and line maps from an image. The SECourses InstantID app installs it as a library.**

<a href="https://www.patreon.com/posts/118469722"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="InstantID Gradio App: 1-Click Face Transfer With Xinsir ControlNet"></a>
<a href="https://furkangozukara.com/apps/instantid-gradio-app-1-click-face-transfer-with-xinsir-controlnet/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=h4-F5Jx-HQo"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[InstantID Gradio App: 1-Click Face Transfer With Xinsir ControlNet](https://www.patreon.com/posts/118469722)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [huggingface/controlnet_aux](https://github.com/huggingface/controlnet_aux)

controlnet_aux packs the annotators of the ControlNet project into one Python package, maintained at Hugging Face. A few lines of code turn a photo into an OpenPose skeleton, a depth map, soft edges or line art for a ControlNet pipeline.

The SECourses installers for InstantID and for Ostris AI-Toolkit install this package from PyPI, so you do not need this copy to run them. If you work in ComfyUI, the node pack comfyui_controlnet_aux does the same job there.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=h4-F5Jx-HQo"><img src="https://img.youtube.com/vi/h4-F5Jx-HQo/maxresdefault.jpg" width="100%" alt="Generative AI Full Course - Lecture 6: No Powerful GPU? Run ComfyUI in Google Colab"></a><br><a href="https://www.youtube.com/watch?v=h4-F5Jx-HQo"><b>Generative AI Full Course - Lecture 6: No Powerful GPU? Run ComfyUI in Google Colab</b></a><br><a href="https://furkangozukara.com/videos/generative-ai-full-course-lecture-6-stack-depth-pose-for-structural/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [InstantID Gradio App: 1-Click Face Transfer With Xinsir ControlNet](https://furkangozukara.com/apps/instantid-gradio-app-1-click-face-transfer-with-xinsir-controlnet/): InstantID Gradio app transfers a face from one photo into new SDXL images with Xinsir ControlNet; block swap lowers 1280x1280 runs to 8.25 GB VRAM.
- [AI Image Generation and Editing Apps](https://furkangozukara.com/topics/ai-image/): Text-to-image and image editing apps and guides: Qwen Image, FLUX, HiDream, SANA, Forge, Automatic1111, InstantID, IC-Light, background removal and more.
- [Face Swap, Deepfake and Talking Avatar Apps](https://furkangozukara.com/topics/face-swap/): FaceFusion, VisoMaster, Rope, Roop Unleashed, Deep Live Cam, LivePortrait, FantasyTalking and other face and portrait apps with 1-click installers.
- [ComfyUI: 1-Click Installer, Presets and Tutorials](https://furkangozukara.com/topics/comfyui/): Our maintained ComfyUI auto installer (Windows, Linux, RunPod, Massed Compute, SimplePod) with Sage Attention, Triton and ready presets, plus every ComfyUI tutorial, update log and preset release.

## 🧩 Related SECourses apps and posts

- **[Ostris AI-Toolkit 1-Click Installers: LoRA Training on Windows & Cloud](https://www.patreon.com/posts/140089077)**: Ostris AI-Toolkit installs automatically on Windows, RunPod, SimplePod and Massed Compute and is now patched to train on custom single-file base models. ([guide](https://furkangozukara.com/apps/ostris-ai-toolkit-1-click-installers-lora-training-on-windows-cloud/))
- **[ComfyUI Auto Installer: 1-Click Windows, Linux & Cloud With Presets](https://www.patreon.com/posts/105023709)**: ComfyUI auto installer that sets up Sage Attention, Triton, xFormers and Flash Attention in one click, with ready presets for image, video and lip sync models. ([guide](https://furkangozukara.com/apps/comfyui-auto-installer-1-click-windows-linux-cloud-with-presets/))

## ❓ Questions and answers

**How do I install controlnet_aux?**

Run `pip install -U controlnet-aux`. The original README below lists the extra packages that DWPose needs.

**Where is the InstantID app that uses it?**

The installer is in the [InstantID post on Patreon](https://www.patreon.com/posts/118469722), for Windows, RunPod, Massed Compute and a free Kaggle notebook.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# ControlNet auxiliary models

This is a PyPi installable package of [lllyasviel's ControlNet Annotators](https://github.com/lllyasviel/ControlNet/tree/main/annotator)

The code is copy-pasted from the respective folders in <https://github.com/lllyasviel/ControlNet/tree/main/annotator> and connected to [the 🤗 Hub](https://huggingface.co/lllyasviel/Annotators).

All credit & copyright goes to <https://github.com/lllyasviel> .

## Install

```
pip install -U controlnet-aux
```

To support DWPose which is dependent on MMDetection, MMCV and MMPose

```
pip install -U openmim
mim install mmengine
mim install "mmcv>=2.0.1"
mim install "mmdet>=3.1.0"
mim install "mmpose>=1.1.0"
```

## Usage

You can use the processor class, which can load each of the auxiliary models with the following code

```python
import requests
from PIL import Image
from io import BytesIO

from controlnet_aux.processor import Processor

# load image
url = "https://huggingface.co/lllyasviel/sd-controlnet-openpose/resolve/main/images/pose.png"

response = requests.get(url)
img = Image.open(BytesIO(response.content)).convert("RGB").resize((512, 512))

# load processor from processor_id
# options are:
# ["canny", "depth_leres", "depth_leres++", "depth_midas", "depth_zoe", "lineart_anime",
#  "lineart_coarse", "lineart_realistic", "mediapipe_face", "mlsd", "normal_bae", "normal_midas",
#  "openpose", "openpose_face", "openpose_faceonly", "openpose_full", "openpose_hand",
#  "scribble_hed, "scribble_pidinet", "shuffle", "softedge_hed", "softedge_hedsafe",
#  "softedge_pidinet", "softedge_pidsafe", "dwpose"]
processor_id = 'scribble_hed'
processor = Processor(processor_id)

processed_image = processor(img, to_pil=True)
```

Each model can be loaded individually by importing and instantiating them as follows

```python
from PIL import Image
import requests
from io import BytesIO
from controlnet_aux import HEDdetector, MidasDetector, MLSDdetector, OpenposeDetector, PidiNetDetector, NormalBaeDetector, LineartDetector, LineartAnimeDetector, CannyDetector, ContentShuffleDetector, ZoeDetector, MediapipeFaceDetector, SamDetector, LeresDetector, DWposeDetector

# load image
url = "https://huggingface.co/lllyasviel/sd-controlnet-openpose/resolve/main/images/pose.png"

response = requests.get(url)
img = Image.open(BytesIO(response.content)).convert("RGB").resize((512, 512))

# load checkpoints
hed = HEDdetector.from_pretrained("lllyasviel/Annotators")
midas = MidasDetector.from_pretrained("lllyasviel/Annotators")
mlsd = MLSDdetector.from_pretrained("lllyasviel/Annotators")
open_pose = OpenposeDetector.from_pretrained("lllyasviel/Annotators")
pidi = PidiNetDetector.from_pretrained("lllyasviel/Annotators")
normal_bae = NormalBaeDetector.from_pretrained("lllyasviel/Annotators")
lineart = LineartDetector.from_pretrained("lllyasviel/Annotators")
lineart_anime = LineartAnimeDetector.from_pretrained("lllyasviel/Annotators")
zoe = ZoeDetector.from_pretrained("lllyasviel/Annotators")
sam = SamDetector.from_pretrained("ybelkada/segment-anything", subfolder="checkpoints")
mobile_sam = SamDetector.from_pretrained("dhkim2810/MobileSAM", model_type="vit_t", filename="mobile_sam.pt")
leres = LeresDetector.from_pretrained("lllyasviel/Annotators")
teed = TEEDdetector.from_pretrained("fal-ai/teed", filename="5_model.pth")
anyline = AnylineDetector.from_pretrained(
    "TheMistoAI/MistoLine", filename="MTEED.pth", subfolder="Anyline"
)

# specify configs, ckpts and device, or it will be downloaded automatically and use cpu by default
# det_config: ./src/controlnet_aux/dwpose/yolox_config/yolox_l_8xb8-300e_coco.py
# det_ckpt: https://download.openmmlab.com/mmdetection/v2.0/yolox/yolox_l_8x8_300e_coco/yolox_l_8x8_300e_coco_20211126_140236-d3bd2b23.pth
# pose_config: ./src/controlnet_aux/dwpose/dwpose_config/dwpose-l_384x288.py
# pose_ckpt: https://huggingface.co/wanghaofan/dw-ll_ucoco_384/resolve/main/dw-ll_ucoco_384.pth
import torch
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
dwpose = DWposeDetector(det_config=det_config, det_ckpt=det_ckpt, pose_config=pose_config, pose_ckpt=pose_ckpt, device=device)

# instantiate
canny = CannyDetector()
content = ContentShuffleDetector()
face_detector = MediapipeFaceDetector()
lineart_standard = LineartStandardDetector()


# process
processed_image_hed = hed(img)
processed_image_midas = midas(img)
processed_image_mlsd = mlsd(img)
processed_image_open_pose = open_pose(img, hand_and_face=True)
processed_image_pidi = pidi(img, safe=True)
processed_image_normal_bae = normal_bae(img)
processed_image_lineart = lineart(img, coarse=True)
processed_image_lineart_anime = lineart_anime(img)
processed_image_zoe = zoe(img)
processed_image_sam = sam(img)
processed_image_leres = leres(img)
processed_image_teed = teed(img, detect_resolution=1024)
processed_image_anyline = anyline(img, detect_resolution=1280)

processed_image_canny = canny(img)
processed_image_content = content(img)
processed_image_mediapipe_face = face_detector(img)
processed_image_dwpose = dwpose(img)
processed_image_lineart_standard = lineart_standard(img, detect_resolution=1024)
```

### Image resolution

In order to maintain the image aspect ratio, `detect_resolution`, `image_resolution` and images sizes need to be using multiple of `64`.
