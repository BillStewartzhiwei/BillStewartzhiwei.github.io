---
title: "Unity Android FFmpeg 集成踩坑手册"
date: 2026-05-15
draft: false
categories: ["Unity"]
tags: ["FFmpeg", "Android", "NDK", "MediaCodec", "Unity"]
description: "在 Unity Android 项目中集成 FFmpeg 进行视频编码的经验总结，包括预编译二进制选择、Runtime.exec 管道通信和常见错误。"
summary: "Unity Android 平台 FFmpeg 集成的完整踩坑记录。"
ShowToc: true
TocOpen: true
---

## 前言

Unity 做视频相关功能（录屏、推流、转码）绕不开 FFmpeg。Android 上的集成坑不少，记录一下。

<!--more-->

## 1. FFmpeg 二进制选择

### 不要自己编译

FFmpeg 交叉编译极其痛苦，推荐用现成的：

| 来源 | 说明 |
|------|------|
| [ffmpeg-android-maker](https://github.com/Javernaut/ffmpeg-android-maker) | 一键编译脚本，支持 MediaCodec |
| [BtbN FFmpeg Builds](https://github.com/BtbN/FFmpeg-Builds) | 官方预编译，但不含 MediaCodec |
| [aaric/ffmpeg-android](https://github.com/aaric/ffmpeg-android) | 针对 Android 优化的构建 |

### 关键：必须带 `h264_mediacodec`

普通 FFmpeg 用 `libx264` 软编，Android 上功耗爆炸。**必须用带 `h264_mediacodec` 的版本**。

```bash
# 验证编码器
ffmpeg -encoders 2>/dev/null | grep mediacodec
# 应该看到: h264_mediacodec, hevc_mediacodec 等
```

## 2. Unity 集成方式

### 方案一：Runtime.exec 管道（推荐）

```csharp
var psi = new ProcessStartInfo
{
    FileName = ffmpegPath,
    Arguments = $"-f rawvideo -pix_fmt rgba -s {w}x{h} -r {fps} " +
                $"-i - -c:v h264_mediacodec -b:v {bitrate}k -f mp4 {outputPath}",
    UseShellExecute = false,
    RedirectStandardInput = true,
    RedirectStandardError = true,
};
var process = Process.Start(psi);
var stdin = process.StandardInput.BaseStream;

// 写入帧数据
stdin.Write(frameData, 0, frameData.Length);
stdin.Flush();
```

### 方案二：NDK Native 绑定

直接调用 FFmpeg 的 C API，性能更好但集成复杂。

```c
// JNI 端
JNIEXPORT void JNICALL Java_com_example_FFmpegEncoder_encodeFrame(
    JNIEnv* env, jobject thiz, jbyteArray frame) {
    // avcodec_send_frame / avcodec_receive_packet
}
```

## 3. 常见问题

### SIGBUS / SIGSEGV 崩溃

大概率是 FFmpeg 二进制架构不对。PICO 4 是 **arm64-v8a**，检查：

```bash
file ffmpeg
# 应该显示: ELF 64-bit LSB shared object, ARM aarch64
```

### 编码器找不到

检查 FFmpeg 编译时是否启用了 mediacodec：

```bash
ffmpeg -encoders 2>/dev/null | grep mediacodec
```

如果为空，换一个包含 mediacodec 的预编译包。

### 内存泄漏

`Process.WaitForExit()` 必须调用，否则 zombie process。在 `OnDestroy` 中一定要清理：

```csharp
void OnDestroy() {
    if (_process != null && !_process.HasExited) {
        _process.StandardInput.Close();
        _process.WaitForExit(3000);
        if (!_process.HasExited) _process.Kill();
    }
}
```

## 总结

- 用 `h264_mediacodec` 硬编，不要软编
- 选择对的 arm64-v8a 预编译包
- `Runtime.exec` 管道方案对小项目够了，大项目考虑 NDK 绑定
- 进程生命周期管理是最大坑
