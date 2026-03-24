# Comfyui-ZNGB-SceneDetect

这是一个基于 PySceneDetect 的 ComfyUI 自定义节点。它可以从已加载的视频中检测场景切换，输出每个场景的一张代表帧，同时将每个场景导出为 mp4 分段文件，并返回场景元数据 JSON。

## 节点信息

- 显示名称：ZNGB-PySceneDetect
- 分类：Video/PySceneDetect
- 类名：PySceneDetectToImages

## 功能特性

- 支持 content、adaptive、threshold 三种场景检测模式
- 为每个检测到的场景输出一张代表图片
- 将每个场景导出为 mp4 分段视频到 ComfyUI temp 目录
- 返回结构化的场景 JSON 元数据
- 可选输出每个场景的缩略图 jpg 文件

## 安装方式

将本目录放入 ComfyUI 的 custom_nodes 目录下：

```bash
custom_nodes/Comfyui-ZNGB-SceneDetect
```

安装依赖：

```bash
pip install -r requirements.txt
```

当前依赖如下：

- scenedetect>=0.6,<0.7
- opencv-python>=4.9,<5
- numpy

安装完成后重启 ComfyUI。

## 输入参数

### 必填参数

- image
  - 类型：IMAGE
  - 一般连接视频加载节点输出的图像帧
  - 运行时不支持 LATENT 输入

- video_info
  - 类型：VHS_VIDEOINFO
  - 请连接 VHS Load Video 的第四个输出，或其他能提供 fps 元数据的兼容视频节点

- method
  - 可选值：content、adaptive、threshold
  - PySceneDetect 使用的场景检测策略

- threshold
  - 浮点数
  - 当前检测模式下使用的阈值

- min_scene_len_sec
  - 浮点数
  - 场景最短时长，单位为秒

- min_scene_len_frames
  - 整数
  - 场景最短时长，单位为帧

- luma_only
  - 布尔值
  - 开启后仅使用亮度信息进行场景检测

### 可选参数

- representative
  - 可选值：start、middle、end
  - 指定每个场景输出哪一帧作为代表帧

- max_width
  - 整数
  - 将代表帧按比例缩放到不超过该宽度

- max_height
  - 整数
  - 将代表帧按比例缩放到不超过该高度

- limit_scenes
  - 整数
  - 大于 0 时，只保留前 N 个检测到的场景

- write_thumbs
  - 布尔值
  - 开启后会把缩略图 jpg 写入磁盘

- thumbs_dir
  - 字符串
  - 缩略图输出目录
  - 留空时默认输出到 ./scene_thumbs

## 输出内容

- images
  - 类型：IMAGE
  - 每个场景一张代表帧，组成一个批次输出

- scenes_json
  - 类型：STRING
  - 包含 fps、检测方式、阈值以及每个场景信息的 JSON 字符串

- scene_count
  - 类型：INT
  - 返回的场景总数

- path_string
  - 类型：STRING
  - 导出的 mp4 分段文件绝对路径，使用换行符拼接

## 分段视频导出规则

每次运行都会在 ComfyUI 的 temp 目录下新建一个随机目录，例如：

```text
ComfyUI/temp/transnet_segments_0833f5f6/
```

目录中的分段文件命名如下：

```text
segment_001.mp4
segment_002.mp4
segment_003.mp4
```

这样可以避免不同任务运行时的文件名冲突。

## 典型工作流

1. 使用兼容的视频加载节点，例如 VHS Load Video。
2. 将图像帧输出连接到 image。
3. 将视频元数据输出连接到 video_info。
4. 运行 ZNGB-PySceneDetect。
5. 使用 images 做预览、筛选或传给后续图像节点。
6. 使用 scenes_json 做元数据分析或流程控制。
7. 使用 path_string 将导出的 mp4 路径传给后续节点。

## 注意事项

- video_info 中必须包含有效的 fps 信息，否则节点会执行失败。
- 节点会先把输入图像批次重新写成一个临时视频，再交给 PySceneDetect 做分析。
- 如果最终没有可用的代表帧，节点会返回一张 1x1 的黑图以保持输出类型稳定。
- 导出的场景视频写入的是 ComfyUI 的 temp 目录，而不是 output 目录。

## 附带工作流

仓库中包含一个示例工作流文件：

- workflow/pysence-detect_workflow.json

## 许可证

详见 LICENSE。