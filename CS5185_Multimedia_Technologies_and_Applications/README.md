# CS5185 Multimedia Technologies and Applications

这份导读按 2026/27 学年 A 学期接触到的主题整理，适合选课前了解内容，也可以用作复习路线。学习顺序按概念之间的关系编排。考核和项目要求以当学期课程公告为准。

## 从像素到视频压缩

| 主题 | 学完可以试着回答的问题 |
| --- | --- |
| 图像表示、采样与量化 | 分辨率和位深各控制什么？缩小图像前为什么常要先做低通滤波？ |
| 图像压缩 | PNG 的无损压缩适合哪些图像？常见的有损 JPEG 为什么会在高压缩率下出现块状痕迹？ |
| 视频压缩 | 相邻帧经常很像，编码器怎么利用这一点？为什么做了运动补偿之后，还要编码预测残差？ |
| 音频压缩 | 采样率、位深和声道数怎样决定未压缩音频的数据量？有损编码怎样利用听觉掩蔽？ |
| 画质评价 | PSNR 和 SSIM 分别能说明什么？分数接近时，实际画面里还能看到哪些差异？ |

先分清**采样**和**量化**。采样决定在什么位置或时刻取值，量化把可能的取值映射到有限个等级。例如，一张未压缩的 1920 × 1080 RGB 图像，每个色彩通道用 8 位，每个像素就占 3 字节。一帧约 6.22 MB，30 帧每秒约 187 MB/s，这还没算音频和容器开销。

接下来可以沿着一条编码流程理解各环节。常见的有损 JPEG 把图像分块，将像素转换成频率系数，再量化系数并编码。视频还可以用已解码的参考帧预测当前画面，记录运动信息和预测残差。画面平稳时，预测往往更容易。遇到快速运动或场景切换，可以单独观察残差和画质的变化。

## 码率与画质小练习

1. 自己拍一段约 10 秒的素材，前半尽量静止，后半包含镜头移动或快速运动。
2. 用同一个编码器做两次压缩，保留相同的分辨率和帧率，分别设较低和较高的目标码率。记录编码参数和实际文件大小。
3. 对照原视频，找一处静止的细节和一处运动的边缘。记下哪里开始变糊、出现块状痕迹或产生拖影。如果计算 PSNR 或 SSIM，也把你肉眼看到的差别记下来。
4. 想一想，如果整段视频的总大小要保持不变，哪些片段值得多分一点码率？把这个判断写成一个可以对照验证的假设。

手算检查：10 秒视频若平均视频码率为 2 Mbit/s，视频数据约为 (2 	imes 10 div 8 = 2.5) MB。比较实际文件时还要考虑音频和容器开销。

## 复习自测

- 降低采样率和降低位深，分别可能在画面里留下什么痕迹？
- 一张有细小文字的截图和一张照片，分别更适合用哪种图像格式？为什么？
- 如果两次编码的文件大小相近，怎样判断哪个结果对人眼更好？

## 2026/27 A 学期课件和习题索引

点击文件名可打开本仓库中的资料。已选课的同学也可以按相同目录和文件名在 Canvas 查找。

| Canvas 目录 | 主题 | 讲义及配套资料 |
| --- | --- | --- |
| Week1 | 多媒体系统、计算机图形和动画 | [Week1.pdf](./Week1/Week1.pdf) |
| Week2 | 图像表示 | [CS5185_Image_Representation.pdf](./Week2/CS5185_Image_Representation.pdf)、[CS5185_Image_Representation_Questions.pptx](./Week2/Tutorial/CS5185_Image_Representation_Questions.pptx)、[CS5185_Image_Representation_Answers.pdf](./Week2/Tutorial/CS5185_Image_Representation_Answers.pdf) |
| Week3 | 采样、量化和服务质量 | [Sampling_and_QoS.pdf](./Week3/Sampling_and_QoS.pdf)、[CS5185_Quantization_tutorial.pdf](./Week3/Tutorial/CS5185_Quantization_tutorial.pdf)、[CS5185_Quantization_Tutorial_Answers.pdf](./Week3/Tutorial/CS5185_Quantization_Tutorial_Answers.pdf) |
| Week4 | 视频压缩基础 | [VC_basic.pdf](./Week4/VC_basic.pdf)、[VC_basic_Tutorial_Questions.pdf](./Week4/Tutorial/VC_basic_Tutorial_Questions.pdf)、[VC_basic_Tutorial_Answers.pdf](./Week4/Tutorial/VC_basic_Tutorial_Answers.pdf) |
| Week5 | 图像压缩 | [Image_Compression.pdf](./Week5/Image_Compression.pdf)、[JPEG_PNG_Tutorial_questions.pdf](./Week5/Tutorial/JPEG_PNG_Tutorial_questions.pdf)、[JPEG_PNG_Tutorial_answers.pdf](./Week5/Tutorial/JPEG_PNG_Tutorial_answers.pdf) |
| Week6 | 视频和音频压缩、期中复习 | [CS5185_Week6_Video_Compression.pdf](./Week6/CS5185_Week6_Video_Compression.pdf)、[Video_Compression_Tutorial_Questions.pdf](./Week6/Tutorial/Video_Compression_Tutorial_Questions.pdf)、[CS5185_Midterm_Review.pdf](./Week6/CS5185_Midterm_Review.pdf) |
| Week8 | 音频压缩与深度生成模型 | [Audio_Compression_and_Deep_Generative_Models.pdf](./Week8/Audio_Compression_and_Deep_Generative_Models.pdf) |
| Week9 | 图像质量评价、视频编码实验 | [CS5185_IQA.pdf](./Week9/CS5185_IQA.pdf)、[FFmpeg_x264_Interactive_Lab_EN.ipynb](./Week9/Tutorial/FFmpeg_x264_Interactive_Lab_EN.ipynb) |
| Week10 | 三维生成、多视图合成与视频压缩实验 | [CS5185_3DGS_Compression.pdf](./Week10/CS5185_3DGS_Compression.pdf)、[02_LLM_API_Video_Compression_EN.ipynb](./Week10/Tutorial/02_LLM_API_Video_Compression_EN.ipynb) |
| Week11 | 具身智能与世界模型 | [CS5185_Embodied_Intelligence_and_World_Models.pdf](./Week11/CS5185_Embodied_Intelligence_and_World_Models.pdf) |
| Week12 | 课程复习 | [CS5185_Revision.pdf](./Week12/CS5185_Revision.pdf) |
| Group Project | 视频编码项目说明与实现附录 | [CS5185_Project_Description.pdf](./Group%20Project/CS5185_Project_Description.pdf)、[CS5185_Implementation_Appendix.pdf](./Group%20Project/CS5185_Implementation_Appendix.pdf) |

## 公开资料

- [CS5185 官方课程大纲（2024/25 版）](https://www.cityu.edu.hk/catalogue/pg/202425/course/CS5185.pdf) 可用于查看课程目标和基本主题。
- [CS4185/5185 往届公开项目示例（2009/10）](https://www.cs.cityu.edu.hk/~howard/Teaching/CS4185-5185-2010-SemA/index.html) 收录了 JPEG 编解码在内的项目示例。
