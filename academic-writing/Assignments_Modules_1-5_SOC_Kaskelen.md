---
title: "Academic Writing for Doctoral Students — Assignments, Modules 1–5"
subtitle: "Digital mapping of soil organic carbon stocks in the Kaskelen River basin"
---

**Supervisors:** A. K. Yershibulov; foreign supervisor: Eleanor Milne, PhD (Colorado State University, USA)

*Draft version 2 (references checked). [Yellow] = your own data or an item still to confirm. See the separate
task list (Russian) for what to do before submission.*

## Module 1 — Research description (400–500 words) + writing plan

### Research description

**What problem do I study?**
Soil is the largest terrestrial store of organic carbon: it holds more carbon than the atmosphere and
vegetation combined (Lal, 2004). Soil organic carbon (SOC) controls soil fertility, water retention and
resistance to erosion. When land is ploughed, overgrazed or built on, part of this carbon is released as
carbon dioxide. My doctoral research estimates and maps SOC stocks in the Kaskelen River basin in
south-eastern Kazakhstan. The Kaskelen River is about 177 km long and drains a catchment of about
[3,620 km²] on the northern slope of the Ile Alatau range before it reaches the Kapshagay reservoir. Its
tributaries include the Bolshaya and Malaya Almatinka, Aksay and Kargalinka rivers, so the basin also
includes part of the Almaty agglomeration. Within this short distance, elevation falls from about
[X] m to about [X] m, and climate, vegetation, soils and land use change strongly.

**Why is it important?**
Kazakhstan has committed to reducing greenhouse gas emissions, and the Ministry of Agriculture plans a
national digital map of soil carbon. To meet these goals, the country needs reliable, spatially detailed
information on how much carbon its soils store and where this carbon is most at risk. Existing
information for the region comes mainly from Soviet-era soil surveys and from global products, such as
SoilGrids, with a resolution of 250 m. These sources are either outdated or too coarse for mountain
catchments, where SOC can change substantially within a few hundred metres. In addition, rapid urban
expansion around Almaty and agricultural change are likely to affect the soils of the basin.

**What do I do?**
I combine field sampling with digital soil mapping (DSM). First, I collect soil samples from
[X] sites, stratified by elevation, land use and soil type, at depths of [0–30 cm and 30–100 cm]. In the
laboratory, I determine organic carbon content [method], bulk density [method] and coarse fragments,
which are needed to calculate SOC stocks (t C ha⁻¹). Second, I prepare environmental covariates that
describe the soil-forming factors: a digital elevation model and its derivatives, climate variables, and
satellite indices from Sentinel-2 and Landsat. Third, I use machine-learning models, such as random
forest, to predict SOC stocks across the basin and to quantify the uncertainty of each prediction.
Finally, I validate the maps with independent samples and compare them with global products.

**What do I expect to find?**
I expect SOC stocks to be highest in the mountain meadow and forest zones and lowest in the arid
foothill plains, on long-cultivated cropland and in urbanised areas. Elevation and vegetation indices are
likely to be the strongest predictors. The research will produce the first high-resolution SOC stock map
of the basin, together with an uncertainty map. These results may support land-use planning, national
greenhouse gas reporting and the design of carbon sequestration projects in Kazakhstan.

*(≈ 490 words)*

### Writing plan

| Day | Time | Duration | Task focus |
|---|---|---|---|
| Monday | [08:00–08:45] | 45 min | New text (draft) |
| Wednesday | [08:00–08:45] | 45 min | New text (draft) |
| Friday | [08:00–09:00] | 60 min | Revise and edit the week's text |
| Saturday | [10:00–10:45] | 45 min | Reading + source matrix |

Rule: phone off, no e-mail, one task per session. Record the word count after each session.

## Module 2 — Personal error list

*Replace the examples with errors found in YOUR diagnostic text (Module 1, Exercise 3).*

| # | Error type | Wrong | Correct |
|---|---|---|---|
| 1 | Articles with names of basins and rivers | Soils of Kaskelen river basin were sampled. | Soils of **the** Kaskelen River basin were sampled. |
| 2 | Uncountable nouns | Many researches give informations about soil carbon. | Many **studies** provide **information** on soil carbon. |
| 3 | Subject–verb agreement with long subjects | The content of organic carbon in the upper horizons are high. | The content of organic carbon in the upper horizons **is** high. |
| 4 | Tense in methods | Samples are collected in 2024 from 0–30 cm. | Samples **were** collected in 2024 from a depth of 0–30 cm. |
| 5 | Heavy nominalization | The carrying out of the prediction of SOC stocks was performed using RF. | **We predicted** SOC stocks with a random forest model. |

Terminology check: *SOC stock* (t C ha⁻¹, a quantity per area) ≠ *SOC content/concentration* (g kg⁻¹ or %).

## Module 3 — Two linked paragraphs (200–300 words)

**Soil organic carbon is a key component of the global carbon cycle and a basic indicator of soil
health.** Soils store more carbon than the atmosphere and vegetation combined (Lal, 2004), so *even*
small changes in this pool can affect atmospheric CO₂ concentrations. *In mountain regions*, SOC stocks
vary strongly with climate and vegetation (Jobbágy & Jackson, 2000). *However*, *these stocks* are also
vulnerable to land-use change: the conversion of native forest and pasture to cropland has reduced SOC
stocks by 42% and 59%, respectively (Guo & Gifford, 2002). *In south-eastern Kazakhstan*, the foothills
of the Ile Alatau have experienced rapid urban expansion, cropland conversion and grazing pressure.
*These pressures* may reduce SOC stocks, *with consequences for* soil fertility, erosion risk and
national greenhouse gas emissions.

**Despite this importance, the spatial distribution of SOC stocks in Kazakh mountain catchments
remains poorly known.** Most available information comes from Soviet-era soil surveys, which describe
soil types but rarely report bulk density and *therefore* cannot be used directly to calculate carbon
stocks. Global products, *such as* SoilGrids, provide continuous maps (Poggio et al., 2021), *but* their
250 m resolution and the small number of local calibration profiles limit their accuracy in steep,
heterogeneous terrain. *As a result*, no high-resolution, field-validated SOC stock map exists for the
Kaskelen River basin. *This gap* makes it difficult to assess the carbon consequences of land-use change
in the region and to design effective carbon sequestration measures.

*(≈ 250 words; topic sentences in bold, linkers in italics)*

## Module 4 — Annotated bibliography (APA 7)

**1.** McBratney, A. B., Mendonça Santos, M. L., & Minasny, B. (2003). On digital soil mapping.
*Geoderma, 117*(1–2), 3–52. https://doi.org/10.1016/S0016-7061(03)00223-4

*Summary.* This review introduces the *scorpan* framework, which predicts soil properties from spatially
explicit factors: soil, climate, organisms, relief, parent material, age and spatial position. The
authors review the statistical methods available for these predictions, from regression to
geostatistics and machine learning. They argue that digital soil mapping can replace or complement
conventional polygon-based soil surveys.
*Use.* I will use the scorpan framework to justify my selection of environmental covariates.

**2.** Minasny, B., McBratney, A. B., Malone, B. P., & Wheeler, I. (2013). Digital mapping of soil
carbon. *Advances in Agronomy, 118*, 1–47. https://doi.org/10.1016/B978-0-12-405942-9.00001-3

*Summary.* The authors review studies that mapped soil carbon with digital soil mapping methods at
different scales. They distinguish between mapping carbon concentration and carbon density (stock) and
discuss how soil carbon change can be mapped and predicted. They identify practical problems, such as
missing bulk density data and the need to report uncertainty.
*Use.* I will use this review to position my study within SOC mapping research and to justify measuring
bulk density.

**3.** Wadoux, A. M. J.-C., Minasny, B., & McBratney, A. B. (2020). Machine learning for digital soil
mapping: Applications, challenges and suggested solutions. *Earth-Science Reviews, 210*, 103359.
https://doi.org/10.1016/j.earscirev.2020.103359

*Summary.* This review examines how machine learning is used in digital soil mapping. The authors
identify eight challenges: sampling, resampling, spatial information, multivariate mapping, uncertainty
analysis, validation, integration of pedological knowledge and model interpretation. They show that
most studies aim to improve prediction accuracy, especially for SOC, but rarely use existing soil
knowledge, and they suggest solutions from other natural sciences.
*Use.* I will follow its recommendations when I design model validation and uncertainty assessment.

**4.** Poggio, L., de Sousa, L. M., Batjes, N. H., Heuvelink, G. B. M., Kempen, B., Ribeiro, E., &
Rossiter, D. (2021). SoilGrids 2.0: Producing soil information for the globe with quantified spatial
uncertainty. *SOIL, 7*(1), 217–240. https://doi.org/10.5194/soil-7-217-2021

*Summary.* The authors describe SoilGrids 2.0, a global set of soil property maps at 250 m resolution,
including organic carbon. The models used soil observations from about 240,000 locations and more than
400 environmental covariates. Each prediction is accompanied by a quantified uncertainty, and accuracy
is lower where few observations are available.
*Use.* I will compare my SOC stock map with SoilGrids 2.0 to evaluate the benefit of local sampling.

**5.** Yapiyev, V., [et al. — full author list from Zotero]. (2018). Top soil physical and chemical
properties in Kazakhstan across a north–south gradient. *Scientific Data, 5*, 180242.
https://doi.org/10.1038/sdata.2018.242

*Summary.* The authors sampled topsoil at 40 sites representing ten major soil types along a transect of
about 2,000 km, in spring and late summer. They measured carbon and nitrogen fractions, bulk density, pH
and electrical conductivity. Total and organic carbon showed a wave-like pattern, with peaks in the
north and south of the country and a minimum in central Kazakhstan, and organic carbon differed
significantly among soil types.
*Use.* I will use this dataset as a national reference for SOC values and bulk density in Kazakh soils.

## Module 5 — Literature review (~800 words, 3 themes, 13 sources, 1 gap)

### Synthesis matrix

| Source | Theme 1: Drivers of SOC | Theme 2: DSM methods | Theme 3: Kazakhstan / Central Asia |
|---|---|---|---|
| Jobbágy & Jackson (2000) | Climate and vegetation control SOC amount and depth distribution | – | – |
| Lal (2004) | Soil = largest terrestrial C pool; land use → losses | – | – |
| Guo & Gifford (2002) | Forest → crop −42%; pasture → crop −59% | – | – |
| Hoppe et al. (2016) | Grazing near settlements → lower organic matter (Kyrgyzstan) | – | Tian Shan pastures |
| McBratney et al. (2003) | – | Scorpan framework | – |
| Minasny et al. (2013) | – | Review; concentration vs stock | – |
| Wadoux et al. (2020) | – | ML challenges; validation | – |
| Meyer & Pebesma (2021) | – | Area of applicability | – |
| Hengl et al. (2017); Poggio et al. (2021) | – | Global 250 m maps with uncertainty | Few local profiles |
| Li et al. (2026) | ET and VPD main drivers | Boruta–RF, R² = 0.48 | Arid Xinjiang |
| Yapiyev et al. (2018) | Organic C differs by soil type | – | 40 sites, national transect |
| Sadenova et al. (2024) | – | DSM with DEMs in foothills | Decarbonisation, Kazakhstan |

### Literature review

**2.1 Controls on soil organic carbon**

Soil organic carbon stocks result from the balance between plant inputs and decomposition, and both
processes are controlled mainly by climate, vegetation and topography (McBratney et al., 2003). At the
global scale, climate is more strongly associated with the absolute amount of SOC, whereas vegetation
type has a slightly stronger influence on its vertical distribution (Jobbágy & Jackson, 2000). In
mountain landscapes, these factors change rapidly with elevation, so SOC stocks are expected to vary
over short distances. Land use further modifies this natural pattern. In a meta-analysis of 74
publications, the conversion of native forest to cropland reduced SOC stocks by 42%, and the conversion
of pasture to cropland reduced them by 59% (Guo & Gifford, 2002). Grazing also matters: in the Tian Shan
of Kyrgyzstan, winter pastures near settlements had lower organic matter contents than the more distant
and less intensively grazed summer pastures (Hoppe et al., 2016). Conversely, improved management can
increase SOC, which is the basis of the "4 per 1000" initiative (Minasny et al., 2017). However, most of
this evidence comes from outside Central Asia, and the combined effects of steep altitudinal gradients,
grazing and urban expansion on SOC in Kazakh mountain catchments have not been quantified.

**2.2 Digital soil mapping of SOC stocks**

Digital soil mapping has become the main approach for producing spatially continuous SOC information.
Following the *scorpan* framework, DSM relates soil observations to environmental covariates that
represent soil-forming factors, such as terrain derivatives, climate surfaces and remote-sensing
indices (McBratney et al., 2003). Early applications relied mainly on regression and geostatistics,
whereas recent studies have increasingly used machine-learning algorithms, particularly random forest
(Minasny et al., 2013; Wadoux et al., 2020). Nevertheless, several methodological problems persist.
First, many studies map carbon concentration rather than stock, because bulk density is often not
measured (Minasny et al., 2013). Second, most machine-learning studies focus on accuracy and rarely
integrate pedological knowledge, interpret their models or analyse uncertainty (Wadoux et al., 2020).
Third, models are often applied to areas whose environmental conditions differ from those of the
training data; Meyer and Pebesma (2021) showed that cross-validation error does not apply outside the
"area of applicability" of a model. Regional studies in arid Central Asia illustrate these limits. In
Xinjiang, a random forest model with Boruta feature selection explained less than half of the variation
in topsoil SOC (R² = 0.48), with evapotranspiration and vapour pressure deficit as the dominant drivers
(Li et al., 2026).

At the global scale, SoilGrids provides 250 m predictions of soil properties with quantified uncertainty
(Hengl et al., 2017; Poggio et al., 2021). These products are valuable where local data are absent.
However, they are trained on about 240,000 locations worldwide, and their accuracy is lower in poorly
sampled regions (Poggio et al., 2021). In mountain terrain, where SOC changes within a few hundred
metres, a 250 m grid cannot capture the local variability that matters for land management.

**2.3 SOC information in Kazakhstan**

In Kazakhstan, knowledge of soil carbon is based mainly on Soviet-era soil surveys and on a limited
number of recent studies. Yapiyev et al. (2018) sampled 40 sites along a 2,000 km north–south transect
and found that organic carbon peaked in the north and south of the country and differed among soil
types. This dataset provides valuable national reference values; however, its sampling density is too
low to describe variation within a single mountain catchment. Sadenova et al. (2024) discussed digital
soil mapping as a tool for decarbonising Kazakh agriculture and noted that DSM in foothill regions
relies on digital elevation models, but they did not produce an SOC stock map for a mountain basin. At
the policy level, the Ministry of Agriculture is developing a methodology for measuring soil carbon and
plans a national digital map of soil carbon content (Kazinform, [year]), which shows a clear demand for
such information.

**Research gap**

Although DSM methods for SOC are well established internationally (Minasny et al., 2013; Wadoux et al.,
2020) and global maps are available (Poggio et al., 2021), no study has yet produced a field-validated,
high-resolution map of SOC stocks, with quantified uncertainty, for a mountain catchment in south-eastern
Kazakhstan. In particular, little is known about how SOC stocks change along the altitudinal gradient of
the Ile Alatau and how grazing, cropland and urban expansion modify this pattern. This study addresses
this gap in the Kaskelen River basin.

*(≈ 880 words)*

### Three gap statements (Exercise 3)

1. "**Few studies have examined** SOC stocks, rather than SOC concentrations, in the mountain catchments
   of south-eastern Kazakhstan."
2. "**Most previous studies have focused on** national transects or cropland topsoils; **however,** the
   altitudinal gradient of the Ile Alatau **has received less attention.**"
3. "**No study has yet combined** field-measured bulk density, machine-learning prediction and an
   assessment of the area of applicability to map SOC stocks in a Kazakh river basin."

## References (APA 7)

Guo, L. B., & Gifford, R. M. (2002). Soil carbon stocks and land use change: A meta analysis. *Global
Change Biology, 8*(4), 345–360. https://doi.org/10.1046/j.1354-1013.2002.00486.x

Hengl, T., Mendes de Jesus, J., Heuvelink, G. B. M., et al. (2017). SoilGrids250m: Global gridded soil
information based on machine learning. *PLoS ONE, 12*(2), e0169748.
https://doi.org/10.1371/journal.pone.0169748 [full author list from Zotero]

Hoppe, F., Zhusui Kyzy, T., Usupbaev, A., & Schickhoff, U. (2016). Rangeland degradation assessment in
Kyrgyzstan: Vegetation and soils as indicators of grazing pressure in Naryn Oblast. *Journal of Mountain
Science, 13*(9), 1567–1583. https://doi.org/10.1007/s11629-016-3915-5

Jobbágy, E. G., & Jackson, R. B. (2000). The vertical distribution of soil organic carbon and its
relation to climate and vegetation. *Ecological Applications, 10*(2), 423–436.
https://doi.org/10.1890/1051-0761(2000)010[0423:TVDOSO]2.0.CO;2

Kazinform. ([year]). *V Kazakhstane budet razrabotana tsifrovaya karta s otrazheniem soderzhaniya
ugleroda v pochvakh* [A digital map of soil carbon content will be developed in Kazakhstan].
https://www.inform.kz/ru/v-kazahstane-budet-razrabotana-tsifrovaya-karta-s-otrazheniem-soderzhaniya-ugleroda-v-pochvah-b88325

Lal, R. (2004). Soil carbon sequestration impacts on global climate change and food security.
*Science, 304*(5677), 1623–1627. https://doi.org/10.1126/science.1097396

Li, Y., Shi, M., Wang, S., Liu, W., Wang, P., Wang, X., Guo, J., & Wu, H. (2026). Unveiling the "sparse
carbon pool": High-resolution mapping and storage estimation of topsoil organic carbon in arid Xinjiang,
China. *Remote Sensing, 18*(5), 728. https://doi.org/10.3390/rs18050728

McBratney, A. B., Mendonça Santos, M. L., & Minasny, B. (2003). On digital soil mapping. *Geoderma,
117*(1–2), 3–52. https://doi.org/10.1016/S0016-7061(03)00223-4

Meyer, H., & Pebesma, E. (2021). Predicting into unknown space? Estimating the area of applicability of
spatial prediction models. *Methods in Ecology and Evolution, 12*(9), 1620–1633.
https://doi.org/10.1111/2041-210X.13650

Minasny, B., Malone, B. P., McBratney, A. B., et al. (2017). Soil carbon 4 per mille. *Geoderma, 292*,
59–86. https://doi.org/10.1016/j.geoderma.2017.01.002 [full author list from Zotero]

Minasny, B., McBratney, A. B., Malone, B. P., & Wheeler, I. (2013). Digital mapping of soil carbon.
*Advances in Agronomy, 118*, 1–47. https://doi.org/10.1016/B978-0-12-405942-9.00001-3

Poggio, L., de Sousa, L. M., Batjes, N. H., Heuvelink, G. B. M., Kempen, B., Ribeiro, E., & Rossiter, D.
(2021). SoilGrids 2.0: Producing soil information for the globe with quantified spatial uncertainty.
*SOIL, 7*(1), 217–240. https://doi.org/10.5194/soil-7-217-2021

Sadenova, M. A., Beisekenov, N. A., Kulenova, N. A., Ualiyev, D. Y., Kamenev, Y. S., & Khamzin, S.
(2024). Decarbonisation strategies for sustainable agricultural development in Kazakhstan. *Chemical
Engineering Transactions, 109*, 457–462. https://doi.org/10.3303/CET24109077

Wadoux, A. M. J.-C., Minasny, B., & McBratney, A. B. (2020). Machine learning for digital soil mapping:
Applications, challenges and suggested solutions. *Earth-Science Reviews, 210*, 103359.
https://doi.org/10.1016/j.earscirev.2020.103359

Yapiyev, V., [et al.]. (2018). Top soil physical and chemical properties in Kazakhstan across a
north–south gradient. *Scientific Data, 5*, 180242. https://doi.org/10.1038/sdata.2018.242
