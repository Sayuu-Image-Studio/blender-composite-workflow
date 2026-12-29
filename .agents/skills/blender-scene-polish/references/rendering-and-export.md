# 渲染和导出

## 检查 API 和运行环境

查看当前 Blender 运行时实际提供的 RNA 属性和节点插槽。按节点类型查找着色器节点，不要依赖随界面语言变化的名称。自己创建并管理的节点可以使用稳定名称。需要设置枚举时，先读取当前可选值。动态枚举可能不会列出所有有效选项，因此列表为空时要用带错误处理的赋值方法确认，不能据此断定选项不存在。

不同版本的 Blender 可能把同一项合成设置放在节点属性里，也可能把它放在输入插槽上。先确认当前版本怎样设置。保存驱动器时，用 Blender 支持的数据块和 RNA 路径指定要引用的内容。有些嵌入式节点树在当前窗口里能用，重新打开工程后引用就失效了。另启动一个 Blender 进程打开副本，确认引用仍然有效。

把工程另存为独立副本，更新其中的相对路径，再用单独的后台进程渲染。辅助脚本不会保存已经载入的 .blend 文件，只依赖 Blender 自带的 Python 和标准库。把下面示例里的 blender 换成已安装的 Blender 程序，并使用绝对路径。参数 --python-exit-code 1 会在脚本出错时把失败状态报告给调用程序。

```sh
blender --background /project/snapshot.blend --python-exit-code 1 --python /skills/blender-scene-polish/scripts/inspect_scene.py -- --output /project/reports/scene.json
blender --background /project/snapshot.blend --python-exit-code 1 --python /skills/blender-scene-polish/scripts/validate_scene.py -- --output /project/reports/validation.json --resolution 1920 1080
blender --background /project/snapshot.blend --python-exit-code 1 --python /skills/blender-scene-polish/scripts/render_comparison.py -- --output-dir /project/images/compare --frame 48 --engines CYCLES EEVEE --cycles-samples 64 --eevee-samples 64
blender --background /project/snapshot.blend --python-exit-code 1 --python /skills/blender-scene-polish/scripts/render_animation_resumable.py -- --output-dir /project/images/animation --start 1 --end 120 --engine EEVEE --samples 64 --video /project/movies/review.mp4
```

按任务需要选择画质。EEVEE 是脚本使用的别名，脚本会查找当前 Blender 版本中对应的渲染器。只有设备支持时才指定 GPU，例如 `--compute-device OPTIX --device GPU`。如果设置不受支持，脚本会明确报错，不会自动改用其他方式。

## 取景、画面收尾和结果比较

检查分辨率百分比和像素宽高比。画幅变化可能在水平传感器适配模式下裁掉主体。先确定要保留的视野，再检查整段镜头的边界。记录镜头、传感器或相机的改动。相机变换改变后，依赖相机的其他系统也可能需要更新。

先分清哪些是采样噪点、哪些是表面纹理、哪些是后期加的颗粒。先降噪，再加画面需要的颗粒。记下颗粒有多明显、按像素或现实尺寸算有多大、怎样随时间变化、在哪种图像空间里添加。改过分辨率后，检查颗粒是否覆盖到画面边缘，有没有被拉长，对比度是否意外改变。比较不同渲染器时，保留相同的合成效果。

比较结果时，使用同一个工程快照、帧、相机、色彩管理和效果，并说明每种渲染器的设置。把着色器或贴图准备时间和稳定渲染时间分开。挑选有代表性的帧做计时，再给出估算范围，不要用一张冷启动帧的耗时乘整段序列。

## 长时间渲染和中断后续渲

动画脚本把合成结果逐帧保存为无损 RGB PNG，同时写出文件清单。每次更新进度时，先把新报告写完，再一次替换旧报告，避免中断时只留半份记录。续渲前，脚本会核对源 .blend 文件的哈希值、依赖文件的大小和修改时间、实际渲染设置，以及已完成的 PNG。渲染期间不要改输入文件或缓存。清单查不到远端未公开的变化，也无法逐个核对所有模拟缓存目录里的文件。相关输入变过，就另存一版工程，换一个输出目录再渲染。

分辨率、帧率、颜色和合成器设置沿用场景本身。要覆盖渲染器或采样值，必须显式提供参数。若输出目录已有最终文件或边框测试图，脚本会拒绝运行。供 H.264 编码使用的缓存为 8 位显示 RGB。调色、透明背景、HDR 或多层通道应使用单独的线性 EXR 或高位深工作流程。

可选 MP4 编码时，合成后的 PNG 会放在已有视频编辑器音轨上方，同时保留原音频。编码需要 sRGB 显示流程，并使用 Standard 视图以及中性风格、曝光和伽马设置。编码时会绕过合成器，避免重复套用显示变换或颗粒。自定义 OCIO、场景序列器音频、多视图、File Output 节点和模拟缓存都要根据项目单独处理。渲染辅助脚本会拒绝处理 File Output 节点，直到它们的路径被单独明确处理。

## 检查实际导出的文件

打开编码后的影片，核对画面尺寸、时长、帧数和帧率。查看首尾帧、关键事件和细节，并听一遍音频。与 PNG 源帧比较时，两边用相同的方式显示颜色。即使整幅图的差异很小，也要放大检查细小的火花或微弱的颗粒还在不在。

在 Windows 上改名之前，先释放解码器和音频文件句柄。如果已完成的影片仍被占用，等进程结束后处理这个已知文件，不要重新渲染。未完成的影片要使用明确的临时文件名。中断时保留已经完成、之后还能复用的帧。