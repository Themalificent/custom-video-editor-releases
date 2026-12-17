# Video Editor for Android: releases

This page holds the Video Editor app for Android (arm64 phones, Android 14 or newer) and a short note for each version.

Install: open the newest release under **Releases**, download the `.apk` file on the phone and open it. Android asks once to allow installs from this source. After that the app looks for newer releases by itself (also Home ▸ More ▸ Check for updates) and installs them; projects and settings stay.

The source code is not published here.

## Third-party parts inside the app
Each line was checked on 17/12/2026 against the part's own licence file (or the licence its Maven package declares).
- RIFE ncnn Vulkan port (nihui/rife-ncnn-vulkan), MIT licence; RIFE v4.6 model (hzwer/Practical-RIFE), MIT licence
- ncnn (Tencent), BSD 3-Clause licence
- LAME 3.100 MP3 encoder (www.mp3dev.org), GNU Library General Public License version 2, built unchanged as its own library `libcvelame.so`; source: https://downloads.sourceforge.net/project/lame/lame/3.100/lame-3.100.tar.gz
- YOLOX (Megvii), Apache License 2.0; RTMPose (OpenMMLab mmpose), Apache License 2.0; OSNet (deep-person-reid), MIT licence; YuNet (OpenCV Zoo), MIT licence
- ONNX Runtime (Microsoft), MIT licence; LiteRT (Google), Apache License 2.0; AndroidX, Jetpack Compose, Media3, Kotlin coroutines, Apache License 2.0
- Material Symbols Rounded icons (google/material-design-icons), Apache License 2.0
