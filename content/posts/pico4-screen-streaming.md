---
title: "PICO 4 实时画面投流方案：从零到可用"
date: 2026-05-29
draft: false
categories: ["VR"]
tags: ["PICO", "FFmpeg", "RTMP", "Unity", "MediaCodec"]
description: "记录在 PICO 4 上实现画面录制与RTMP推流的完整过程，包括 AsyncGPUReadback 帧采集、FFmpeg h264_mediacodec 编码和 Node.js 服务端。"
summary: "PICO 4 上实现录屏+RTMP推流的技术方案详解。"
ShowToc: true
TocOpen: true
---

## 背景

在 VR 开发中，经常需要将头显画面实时传输到 PC 端供他人观看（演示、教学、远程协作等场景）。PICO 4 基于 Android 平台，这给了我们使用标准 Android 工具链的可能。

<!--more-->

## 架构概览

```
PICO VR Camera
    │
    ▼
PICOScreenCapture (AsyncGPUReadback, 30fps)
    │  OnFrameReady → byte[] RGBA
    ├──────────────┬──────────────┐
    ▼              ▼
FFmpeg #1        FFmpeg #2
(h264→MP4)       (h264→FLV→RTMP)
    │              │
    ▼              ▼
本地存储         RTMP推流
Recordings/      rtmp://PC:1935/live/pico4
```

## 关键技术点

### 1. 帧采集 — AsyncGPUReadback

传统的 `Texture2D.ReadPixels` 会阻塞 GPU 管线，导致掉帧。改用 `AsyncGPUReadback.Request`：

```csharp
var request = AsyncGPUReadback.Request(rt, 0, TextureFormat.RGBA32);
request.WaitForCompletion();
var data = request.GetData<byte>();
```

实测延迟 3-8ms，对 30fps 采集影响极小。

### 2. 编码 — h264_mediacodec

Android 上使用硬件编码器是必须的。PICO 4 的 XR2 Gen 1 芯片提供了高效的 H.264 硬编：

```bash
ffmpeg -f rawvideo -pix_fmt rgba -s 1920x1920 -r 30 \
  -i - -c:v h264_mediacodec -b:v 8M -preset ultrafast \
  -pix_fmt yuv420p -f flv rtmp://192.168.0.125:1935/live/pico4
```

### 3. 服务端 — node-media-server

Node.js 搭建 RTMP 接收服务，自动转 HTTP-FLV 供浏览器观看。

## 踩坑记录

- **管线输出格式**: RGBA 直接入 FFmpeg 需要 `-pix_fmt rgba`，否则颜色错乱
- **码率控制**: XR2 硬编 `-b:v` 对 CBR 支持不完美，需搭配 `-maxrate` + `-bufsize`
- **分辨率**: PICO 4 单眼 1920x1920，推流建议 1920x1920 或等比缩放到 1280x1280

## 源码

完整项目见 [PICOStreamDemo](https://github.com/zhiwei3217/PICOStreamDemo)。
