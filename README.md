## 你好，我是 Nian Nian 🎧

厦门大学在读本科生，对**声音与语音方向**很感兴趣，正在从最基础的**语音增强 / 降噪**入门。
我喜欢按公式把经典方法从零写一遍——尽量做到**简单、可复现、离线可跑**，让每一步都能对着代码读懂。

![Focus](https://img.shields.io/badge/focus-语音增强%20%2F%20降噪-1f6feb)
![Level](https://img.shields.io/badge/level-本科入门-8957e5)
![Style](https://img.shields.io/badge/style-简单%20·%20可复现%20·%20离线可跑-2ea043)

---

### 🔧 常用工具

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?logo=python&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-000000?logo=ruff&logoColor=white)

围绕数字信号处理（DSP）与单通道语音增强做小工具，尽量只依赖 `numpy` + `scipy`，避免需要编译的重型依赖。

---

### 📌 精选项目

#### [denoise-lab](https://github.com/hrobers3/denoise-lab) · `Python`

> 纯 Python 语音降噪入门工具包：把谱减法、维纳滤波、log-MMSE 等经典单通道降噪方法从零实现，配套 SNR / PESQ 风格的评估与可视化。

- 🎛️ **四种经典降噪**：谱减法、维纳滤波、log-MMSE、频谱噪声门；外加一个学习式的**监督式 NMF**（先学语音/噪声基，再做软掩码分离）。
- 📏 **六个评估指标**：SNR、分段 SNR、SI-SDR、对数谱距离、STOI 近似、PESQ 风格综合分。
- 🧪 **自带合成数据**：内置合成语音 + 加噪，不下载任何语料即可跑通全部示例。
- 🖥️ **命令行可用**：`denoiselab denoise / evaluate / plot`。
- ✅ **零系统依赖**：核心只用 `numpy` + `scipy`，WAV I/O 走 `scipy.io.wavfile`；MIT 许可证。

---

### 🌱 正在做 & 在学

- 把经典单通道降噪方法逐个吃透，对照论文公式复现，并整理成能复现的实验与设计笔记。
- 学习客观评估指标（SNR / 分段 SNR / SI-SDR / STOI / PESQ）各自的适用场景与局限。
- 后续想从传统 DSP 方法慢慢过渡到学习式的语音增强。

### 💡 一点小原则

- 优先**离线可跑**、结果**可复现**，不追黑箱、不堆重依赖。
- 代码尽量能对着公式一步步读懂，方便自己和别人入门。

<sub>📍 Xiamen, China · 本科在读 · 慢慢学，边做边记 📝</sub>
