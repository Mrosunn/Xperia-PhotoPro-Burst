# 摄影大师增强

**Xperia 1 III · Android 13**　0.1.36　|　MroSung

在摄影大师原来的拍摄模式菜单里加入超高连拍、HDR 高速连拍，并在 BASIC 主摄提供独立的快速夜景。

适配机型：XQ-BC72 国行，固件 61.2.G.0.72A。组件：`dev.mrosung.burst`。

**[下载本地组装包](https://github.com/Mrosunn/Xperia-PhotoPro-Burst/releases/download/v0.1.36/Xperia-PhotoPro-Burst-0.1.36-kit.zip)** · [所需文件及版本校验](https://github.com/Mrosunn/Xperia-PhotoPro-Burst/blob/v0.1.36/tools/REQUIRED.json)

此附件不能直接安装。下载同一发行页的 `assemble.py`，将自己持有的匹配文件放入 `deps` 目录，使用 Python 3 执行：

```text
python assemble.py Xperia-PhotoPro-Burst-0.1.36-kit.zip deps output
```

组装只在电脑上进行，所有依赖及成品都要通过 SHA-256 校验，成功后安装 `output/PhotoPro-Burst-0.1.36.apk`。

## 功能

- 在 BASIC 和专业档的拍摄模式中选择「连拍：超高」或「HDR 连拍：高」。选项随镜头和当前设置变化；主摄超高连拍目标为 30 张/秒，实际速度会随光线和处理负载变化。
- HDR 连拍根据明暗调整曝光差，兼顾亮部、暗部和边缘。支持原厂手动选点框、连续对焦、连拍进度、方向标记与相册跳转。
- BASIC 的 24 mm 夜景使用短曝光多帧，保留四代低光 HDR、八代高光保护和配准、暗部降噪与补色。打开「更多」或切换到其他档位时收起夜景入口。

## 使用

1. 适配摄影大师 1.3.2.A.0.16。安装扩展 APK，在 LSPosed 中启用，勾选摄影大师，重启应用。
2. 在拍摄模式中选择对应连拍，按住快门拍摄，松开后等待进度结束。画面中的张数和处理队列都不是帧率读数。
3. 使用夜景时回到 BASIC、24 mm、单张拍摄，再点夜景图标。连拍和夜景互斥。退出时切回单张，停用模块后重启摄影大师即可恢复。

配套项目：[三摄拍照与录像算法](https://github.com/Mrosunn/Xperia-Camera-Algorithms)

包含原厂影像处理依赖，完整包供个人恢复。夜景采用最多五张基准帧，必要时另加短曝光，单帧上限 32 ms，不是整张照片的处理时间。

## 实机画面

**摄影大师 · 新增连拍档位**

<a href="docs/images/burst-modes.png"><img src="docs/images/burst-modes.png" alt="摄影大师 · 新增连拍档位" width="800"></a>

**超高连拍 · 实际拍摄与处理队列**

<a href="docs/images/burst-fast.jpg"><img src="docs/images/burst-fast.jpg" alt="超高连拍 · 实际拍摄与处理队列" width="800"></a>

**HDR 高速连拍 · 实际拍摄**

<a href="docs/images/burst-hdr.jpg"><img src="docs/images/burst-hdr.jpg" alt="HDR 高速连拍 · 实际拍摄" width="800"></a>

**BASIC 主摄 · 快速夜景**

<a href="docs/images/night.png"><img src="docs/images/night.png" alt="BASIC 主摄 · 快速夜景" width="430"></a>
