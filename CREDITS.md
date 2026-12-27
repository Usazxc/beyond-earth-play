# 超越地球 · 试玩版素材署名

飞船、空间站、基地、粒子、合成音效与界面由本项目程序生成。黄昏天空为项目生成图，截图均由本版游戏实际运行取得。飞行器是游戏化近似模型。本作独立制作，与 NASA、ESA、JPL、Caltech、SpaceX 或其他数据提供方无隶属关系，也未获其背书。

## 渲染

[Three.js r160](https://github.com/mrdoob/three.js/tree/r160) · [MIT 许可及版权声明](LICENSE-three.txt)。

## 地球与云层

- 地表采用 NASA Earth Observatory 的 [Blue Marble Next Generation](https://science.nasa.gov/earth/earth-observatory/blue-marble-next-generation/base-topography/)，2004 年 8 月地形合成图，缩放并转为 JPEG。
- 夜面采用 NASA Earth Observatory 的 [Black Marble 2016](https://science.nasa.gov/earth/earth-observatory/earth-at-night/maps/) 灰度夜光合成图，缩放并转为 JPEG。
- 云图采用 Matt Eason 的 [Live Cloud Maps](https://github.com/matteason/live-cloud-maps#licence--attribution) 快照，极区融合 [NASA Blue Marble 2002](https://science.nasa.gov/earth/earth-observatory/the-blue-marble-true-color-global-imagery-at-1km-resolution/) 云图。感谢 Reto Stöckli 与 Robert Simmon。云图经过合成、缩放和编码，云层运动为模拟效果。

Contains modified EUMETSAT data

## 太阳系

- 月球采用 NASA Goddard Scientific Visualization Studio、Ernie Wright 的 [CGI Moon Kit](https://science.nasa.gov/svs/cgi-moon-kit/)，LRO / LROC WAC、LOLA 数据。彩色纹理转为 JPEG，高程重采样并以米为单位存储。
- 水星、火星、金星表面及金星大气采用 [Solar System Scope / INOVE](https://www.solarsystemscope.com/textures/) 贴图，依据 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 使用，经缩放、重新编码及游戏光照处理。
- 木星采用 [Hubble OPAL 2019](https://science.nasa.gov/asset/hubble/jupiter-global-map-2019/) 全球影像，转为 JPEG 并叠加模拟云丝。影像署名为 NASA, ESA, A. Simon (Goddard Space Flight Center), and M.H. Wong (University of California, Berkeley)。
- 轨道采用 [JPL DE440s](https://naif.jpl.nasa.gov/pub/naif/generic_kernels/spk/planets/) 和 [JUP365](https://naif.jpl.nasa.gov/pub/naif/generic_kernels/spk/satellites/) 数据。感谢 NASA/JPL Solar System Dynamics 和 NAIF。BEYOND EARTH 将 2020–2050 年的相关位置系数提取为游戏专用数据，配合自有算法读取。游戏中的轨道、光照和模拟恒星仅供体验，不可用于实际导航。

以上授权各自适用于对应内容。项目其余内容未附额外的开源授权。
