# 点目标探测仿真 / Point Target Detection

红外点目标探测全链路仿真（单文件网页，数据内置，无需联网、无需后端）：

- 普朗克辐射 + H₂O/CO₂ 尾焰辐射 → 大气透过 → 光学与探测器链路
- 遍历 2–8 μm 全部 180300 组起止谱段，寻找空间信噪比 SSNR 最大的探测谱段
- SSNR ≥ 5 时进行检测仿真：多尺度云背景 + 高斯弥散点目标 → 最大中值滤波 → CFAR 判决
- Figure 9 为逐点选点过程动画，可导出 GIF

算法与 MATLAB 脚本 `RemoteSensing20260813_2.m` 等价。

## 部署

仓库里只有 `index.html` 一个文件。在 GitHub 仓库的
Settings → Pages → Build and deployment → Source 选 “Deploy from a branch”，
分支选 `main`、目录选 `/ (root)`，保存后等一两分钟即可通过
`https://<用户名>.github.io/<仓库名>/` 访问。
