# 超越地球 · 试玩版素材署名

空间站、基地、粒子、合成音效与界面由本项目制作。黄昏天空为项目生成图，截图来自游戏的完整航程和轻量试玩。飞行器是游戏化近似模型。本作独立制作，与 NASA、ESA、JPL、Caltech、SpaceX 或其他数据提供方无隶属关系，也未获其背书。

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

## 舰队与展厅

- H06-B 依据原资产 metadata 署名 grab3d.com，[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)。已进行网格简化、重新涂装和纹理调整。
- 白鹭号、地平线号、远航者、玄霆号、ATLAS 09、天穹港与指挥厅展示为项目制作。网页 H03 使用另行设计的舰体。白鹭号查看器使用 Three.js r160 的 GLTFLoader、OrbitControls 和 BufferGeometryUtils，适用上面的 MIT 许可。
- 行星展屏来自上述天体贴图及程序渲染。行星知识参考 [NASA Science](https://science.nasa.gov/solar-system/)。飞行时的物理量与时间有简化。

## 航行与观测数据

- [NASA/IPAC Extragalactic Database · NED Local Volume Sample](https://doi.org/10.26132/NED8)，Cook et al. (2023)。选取 2026-04-24 与 2026-12-16 快照的距离、投影及光度等字段，转换为分区星表与观测索引。系外行星使用 [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/) PSCompPars 数据。两个数据库由 Caltech 的 IPAC 在 NASA 支持下运行。
- 近邻恒星采用 ESA Hipparcos 主表，Perryman 等 (1997)，CDS I/239，[NASA HEASARC](https://heasarc.gsfc.nasa.gov/W3Browse/star-catalog/hipparcos.html) 和 [IAU WGSN](https://exopla.net/star-names/modern-iau-star-names/) 名称。系外行星距离补充采用 [The Extrasolar Planets Encyclopaedia](https://exoplanet.eu/readme/) 的 star_distance 数据，经过筛选及名称关联，依据 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。
- 本项目使用欧洲空间局 [Gaia](https://www.cosmos.esa.int/web/gaia) 任务的数据，由 [Gaia Data Processing and Analysis Consortium (DPAC)](https://www.cosmos.esa.int/web/gaia/dpac/consortium) 处理。DPAC 的资金由国家机构提供，尤其是参与 Gaia 多边协议的机构。Gaia Collaboration 等，2023，A&A 674, A1，Gaia Data Release 3。Wolf 359 的 Gaia 编号参考法国斯特拉斯堡 CDS 的 [SIMBAD 数据库](https://simbad.harvard.edu/simbad/sim-id?Ident=Wolf+359)。
- 梅西耶天体参考 NASA [A Guide to Smartphone Astrophotography](https://science.nasa.gov/wp-content/uploads/2023/09/Astrophotography_Guide.pdf) 表 4。星团采用 Emily L. Hunt 和 Sabine Reffert (2024)，[A&A 686 A42](https://doi.org/10.1051/0004-6361/202348662)，[CDS VizieR](https://doi.org/10.26093/cds/vizier.36860042)，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。按观测条件及成员概率筛选，转换坐标并和已有航点去重。
- 矮星系和星团补充取自 Andrew B. Pace 等人的 [Local Volume Database v1.1.3](https://doi.org/10.5281/zenodo.24739701)，CC0 1.0。已按确认状态筛选并匹配宿主。
- 部分缺失距离参考 [M62](https://academic.oup.com/mnras/article/530/2/1436/7632774)、[M4](https://science.nasa.gov/missions/hubble/oldest-known-planet-identified/) 和 [Han 等关于 OGLE-2016-BLG-1227L 的论文](https://arxiv.org/abs/1911.11953)。所有渲染和未编目巡测星仅供游戏体验。

## 地球飞行与地形

- Global relief sampled from [GMT earth_relief_10m_p](https://www.generic-mapping-tools.org/remote-datasets/earth-relief.html), SRTM15+ (Tozer et al., 2019, [doi:10.1029/2019EA000658](https://doi.org/10.1029/2019EA000658)). Resampled grid packed as integer metres. Land, shore and bathymetry are approximate.
- Terrain Tiles were accessed on 2026-12-17 from https://registry.opendata.aws/terrain-tiles/ . Mapzen Terrain Tiles / [Tilezen Joerd attribution](https://github.com/tilezen/joerd/blob/master/docs/attribution.md). Australia terrain data © Commonwealth of Australia (Geoscience Australia) 2017. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Global GMTED2010 and SRTM terrain data courtesy of the U.S. Geological Survey. S34E150 Skadi grid cropped, reordered, packed and edge-blended with GMT relief.
- Cities and generalized road geometry adapted from [Natural Earth](https://www.naturalearthdata.com/about/), 1:10m cultural vectors, public domain. Small roads and buildings outside the surveyed area are illustrative.
- Midtown outlines and roof elevations adapted from [NYC Open Data · Building Footprints](https://data.cityofnewyork.us/d/5zhs-2jue), NYC Office of Technology and Innovation. Bounding-box subset, exterior rings converted to local metres, generated walls and lighting. No endorsement or warranty by the City of New York. [NYC terms](https://www.nyc.gov/home/terms-of-use.page).
- No Google imagery, 3D tiles or API credentials are included.
