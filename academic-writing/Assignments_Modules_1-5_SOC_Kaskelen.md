# Academic Writing for Doctoral Students — Assignments for Modules 1–5

**Dissertation topic:** Digital mapping of soil organic carbon stocks in the Kaskelen River basin
(Қаскелең өзені алабындағы топырақтың органикалық көміртек қорларын цифрлық картографиялау /
Цифровое картографирование запасов почвенного органического углерода бассейна реки Каскелен)

**Supervisors:** A. K. Yershibulov; foreign supervisor: Eleanor Milne, PhD (Colorado State University, USA)

---

> **Прочитайте перед использованием (важно).**
> 1. Это **образцы-черновики**, а не готовые работы для сдачи. В Модуле 4 (слайд 9) прямо сказано: выдавать
>    текст, созданный ИИ, за свой — это плагиат. Используйте эти тексты как модель: перепишите их своими
>    словами, добавьте свои данные и укажите использование ИИ, если этого требует курс (чек-лист Модуля 2,
>    «Final check»).
> 2. Всё в **[квадратных скобках]** — места для ваших реальных данных (число разрезов, площадь бассейна,
>    годы, значения). Я не вставлял выдуманных чисел о бассейне Каскелена.
> 3. Ссылки в Модулях 4–5 — реальные международные публикации, но **проверьте каждую** (DOI, страницы) в
>    Zotero/Mendeley перед сдачей. Ссылки с пометкой ⚠ найдены поиском и требуют обязательной проверки
>    полного текста.
> 4. Формулировки о почвах бассейна (высотная поясность и т. п.) даны в общем виде — уточните их по
>    своим полевым данным и литературе.

---

## Module 1 — Research description (400–500 words) + writing plan

### Research description

**What problem do I study?**
Soil is the largest terrestrial store of organic carbon, holding more carbon than the atmosphere and
vegetation combined. Soil organic carbon (SOC) controls soil fertility, water retention and resistance to
erosion. When land is ploughed, overgrazed or built on, part of this carbon is released to the atmosphere
as carbon dioxide. My doctoral research estimates and maps SOC stocks in the Kaskelen River basin, a
[≈ X km²] catchment on the northern slope of the Ile Alatau range in south-eastern Kazakhstan. The basin
extends from high mountains at about [X] m above sea level to irrigated plains at about [X] m, so climate,
vegetation, soils and land use change strongly over a short distance.

**Why is it important?**
Kazakhstan has committed to reducing greenhouse gas emissions and to developing climate-smart
agriculture. To meet these goals, the country needs reliable, spatially detailed information on how much
carbon its soils store and where this carbon is most at risk. Existing information for the region comes
mainly from Soviet-era soil surveys and from global products, such as SoilGrids, with a resolution of
250 m. These sources are either outdated or too coarse for mountain catchments, where SOC can change
substantially within a few hundred metres. In addition, the Kaskelen basin lies close to Almaty, and
rapid urban expansion and agricultural change are likely to affect its soils.

**What do I do?**
I combine field sampling with digital soil mapping (DSM). First, I collect soil samples from
[X] sites, stratified by elevation, land use and soil type, at depths of 0–30 cm [and 30–100 cm]. In the
laboratory, I determine organic carbon content, bulk density and coarse fragments, which are needed to
calculate SOC stocks (t C ha⁻¹). Second, I prepare environmental covariates that describe the
soil-forming factors: a digital elevation model and its derivatives, climate variables, and satellite
indices from Sentinel-2 and Landsat. Third, I use machine-learning models, such as random forest, to
predict SOC stocks across the basin and to quantify the uncertainty of each prediction. Finally, I
validate the maps with independent samples and compare them with global products.

**What do I expect to find?**
I expect SOC stocks to be highest in the mountain meadow and forest zones and lowest in the arid
foothill plains and on long-cultivated cropland. Elevation and vegetation indices are likely to be the
strongest predictors. The research will produce the first high-resolution SOC stock map of the basin,
together with an uncertainty map. These results may support land-use planning, national greenhouse gas
reporting and the design of carbon sequestration projects in Kazakhstan.

*(≈ 470 words)*

### Writing plan (example — adapt to your timetable)

| Day | Time | Duration | Task focus |
|---|---|---|---|
| Monday | 08:00–08:45 | 45 min | New text (draft) |
| Wednesday | 08:00–08:45 | 45 min | New text (draft) |
| Friday | 08:00–09:00 | 60 min | Revise and edit the week's text |
| Saturday | 10:00–10:45 | 45 min | Reading + source matrix |

Rule: phone off, no e-mail, one task per session. Record the word count after each session.

---

## Module 2 — Revision + personal error list

### Revision
Revise your diagnostic text and the research description above with the self-editing checklist
(Module 2, slides 20–22). Check in particular: sentence length 15–25 words; past tense in methods
("samples were collected"), present tense for facts ("SOC controls soil fertility"); articles
("a random forest model", "the Kaskelen River basin"); and *data were*/*data was* according to your
target journal.

### Personal error list — typical errors for this topic (replace with YOUR five errors)

| # | Error type | Wrong | Correct |
|---|---|---|---|
| 1 | Articles with names of basins and rivers | Soils of Kaskelen river basin were sampled. | Soils of **the** Kaskelen River basin were sampled. |
| 2 | Uncountable nouns | Many researches give informations about soil carbon. | Many **studies** provide **information** on soil carbon. |
| 3 | Subject–verb agreement with long subjects | The content of organic carbon in the upper horizons are high. | The content of organic carbon in the upper horizons **is** high. |
| 4 | Tense in methods | Samples are collected in 2024 from 0–30 cm. | Samples **were** collected in 2024 from a depth of 0–30 cm. |
| 5 | Heavy nominalization | The carrying out of the prediction of SOC stocks was performed using RF. | **We predicted** SOC stocks with a random forest model. |

Also check: "SOC stock" (t C ha⁻¹, a quantity per area) vs "SOC content/concentration" (g kg⁻¹ or %) —
do not mix these terms.

---

## Module 3 — Two linked paragraphs (200–300 words)

Topic sentences are in **bold**; linkers are marked with *italics* (circle them on paper).

**Soil organic carbon is a key component of the global carbon cycle and a basic indicator of soil
health.** Globally, soils store more carbon than the atmosphere and vegetation combined, and *even*
small changes in this pool can affect atmospheric CO₂ concentrations. *In mountain regions*, SOC stocks
vary strongly with elevation, climate and vegetation. *However*, these stocks are also highly
vulnerable to land-use change. *In south-eastern Kazakhstan*, the foothills of the Ile Alatau have
experienced rapid urban expansion, cropland conversion and grazing pressure. *These pressures* may
reduce SOC stocks, *with consequences for* soil fertility, erosion risk and national greenhouse gas
emissions.

**Despite this importance, the spatial distribution of SOC stocks in Kazakh mountain catchments
remains poorly known.** Most available information comes from Soviet-era soil surveys, which describe
soil types but rarely report bulk density and *therefore* cannot be used directly to calculate carbon
stocks. Global products, *such as* SoilGrids, provide continuous maps, *but* their 250 m resolution and
the small number of local calibration profiles limit their accuracy in steep, heterogeneous terrain.
*As a result*, no high-resolution, field-validated SOC stock map exists for the Kaskelen River basin,
and the uncertainty of current estimates is unknown. *This gap* makes it difficult to assess the
carbon consequences of land-use change in the region and to design effective carbon sequestration
measures.

*(≈ 230 words)*

**Topic-sentence test:** Read only the two bold sentences — they tell the story: SOC matters → it is
poorly mapped here.

---

## Module 4 — Annotated bibliography (five key sources, APA 7)

> Ниже — реальные публикации. Резюме написаны по известному содержанию статей; перед сдачей прочитайте
> хотя бы аннотацию и выводы каждой и перепишите резюме своими словами (метод «Read–Close–Write–Compare»).

**1.** McBratney, A. B., Mendonça Santos, M. L., & Minasny, B. (2003). On digital soil mapping.
*Geoderma, 117*(1–2), 3–52. https://doi.org/10.1016/S0016-7061(03)00223-4

*Summary.* This review introduces the *scorpan* framework, which predicts soil properties from
spatially explicit factors: soil, climate, organisms, relief, parent material, age and spatial position.
The authors review the statistical methods available for these predictions, from regression to
geostatistics and machine learning. They argue that digital soil mapping can replace or complement
conventional polygon-based soil surveys. The paper established the conceptual basis for most later
DSM studies.
*Use.* I will use the scorpan framework to justify my selection of environmental covariates.

**2.** Minasny, B., McBratney, A. B., Malone, B. P., & Wheeler, I. (2013). Digital mapping of soil
carbon. *Advances in Agronomy, 118*, 1–47. https://doi.org/10.1016/B978-0-12-405942-9.00001-3

*Summary.* The authors review studies that mapped soil carbon with digital soil mapping methods across
different scales. They show that most studies used legacy data, relied on terrain and remote-sensing
covariates, and mapped topsoil only. They identify key problems, including the lack of bulk density
data and poor reporting of uncertainty. The review recommends standard depths and validation with
independent data.
*Use.* I will use this review to position my study within SOC mapping research and to justify measuring
bulk density.

**3.** Wadoux, A. M. J.-C., Minasny, B., & McBratney, A. B. (2020). Machine learning for digital soil
mapping: Applications, challenges and suggested solutions. *Earth-Science Reviews, 210*, 103359.
https://doi.org/10.1016/j.earscirev.2020.103359

*Summary.* This review analyses how machine-learning algorithms, especially random forest, are used in
digital soil mapping. The authors show that many studies focus on prediction accuracy but neglect
pedological interpretation, uncertainty and appropriate validation. They propose solutions, such as
spatial cross-validation and the use of interpretable models. The paper is a critical guide to good
practice.
*Use.* I will follow its recommendations when I design model validation and uncertainty assessment.

**4.** Poggio, L., de Sousa, L. M., Batjes, N. H., Heuvelink, G. B. M., Kempen, B., Ribeiro, E., &
Rossiter, D. (2021). SoilGrids 2.0: Producing soil information for the globe with quantified spatial
uncertainty. *SOIL, 7*(1), 217–240. https://doi.org/10.5194/soil-7-217-2021

*Summary.* The authors describe the second version of SoilGrids, a global set of soil property maps at
250 m resolution, including organic carbon density and stocks. The maps were produced with quantile
random forest models trained on about 240,000 soil profiles and global covariates. Each prediction is
accompanied by a 90% prediction interval. The authors note that accuracy is lower in regions with few
training profiles.
*Use.* I will compare my SOC stock map with SoilGrids 2.0 to evaluate the benefit of local sampling.

**5.** ⚠ [Authors]. (2023). Soil fertility assessment of agricultural land in the Almaty region using
GIS technologies. *Journal of Geography and Environmental Management, 69*(2).
https://doi.org/10.26577/JGEM.2023.v69.i2.04
— *Найдено поиском; авторов, страницы и содержание проверьте по полному тексту:*
https://bulletin-geography.kaznu.kz/index.php/1-geo/en/article/view/1249

*Summary (complete after reading).* The study assesses the fertility of agricultural soils in the Almaty
region with GIS and digital mapping, including organic carbon content and acidity. [Add: sample size,
method, main results with numbers.]
*Use.* This is one of the few regional studies, so I will use it to describe the current state of SOC
knowledge in the Almaty region.

*Other strong candidates:* Hengl et al. (2017), SoilGrids250m, *PLoS ONE, 12*(2), e0169748;
FAO (2018), *Global Soil Organic Carbon Map (GSOCmap) Technical Report*; Lal (2004), *Science, 304*,
1623–1627; Minasny et al. (2017), "Soil carbon 4 per mille," *Geoderma, 292*, 59–86;
Meyer & Pebesma (2021), *Methods in Ecology and Evolution, 12*, 1620–1633 (area of applicability).
Also ask your foreign supervisor for her key papers on SOC modelling and the national/regional
carbon-assessment literature.

---

## Module 5 — Literature review section (~800 words, ≥ 2 themes, ≥ 8 sources, 1 gap)

### Synthesis matrix (fill in after reading)

| Source | Theme 1: Drivers of SOC in mountain landscapes | Theme 2: DSM methods for SOC | Theme 3: SOC data in Kazakhstan / Central Asia |
|---|---|---|---|
| Jobbágy & Jackson (2000) | Climate & vegetation control SOC depth distribution | – | – |
| Lal (2004) | Land-use change → SOC loss | – | – |
| McBratney et al. (2003) | Scorpan factors | Conceptual framework | – |
| Minasny et al. (2013) | – | Review; bulk density gap | – |
| Wadoux et al. (2020) | – | ML, validation issues | – |
| Hengl et al. (2017); Poggio et al. (2021) | – | Global RF maps, uncertainty | Few profiles in the region |
| Meyer & Pebesma (2021) | – | Area of applicability | – |
| Yapiyev et al. (2018) ⚠ | – | – | Topsoil data, few sites |
| Almaty GIS study (2023) ⚠ | – | GIS mapping | Regional SOC content |

### Literature review (draft)

**2.1 Controls on soil organic carbon in mountain landscapes**

Soil organic carbon stocks result from the balance between plant inputs and decomposition, and both
processes are controlled mainly by climate, vegetation and topography (Jobbágy & Jackson, 2000;
McBratney et al., 2003). In mountain regions, these factors change rapidly with elevation: cooler and
wetter conditions at higher altitudes slow decomposition and favour SOC accumulation, whereas warm, dry
foothills store less carbon. Several studies have therefore identified elevation and its climatic
correlates as the strongest predictors of SOC in mountain catchments [add 2–3 mountain DSM studies,
e.g., from the Alps, Himalaya, Tian Shan]. Land use further modifies this natural pattern. The
conversion of grassland and forest to cropland typically reduces topsoil SOC, and the losses may be
substantial in the first decades after cultivation (Lal, 2004). Conversely, improved management can
increase SOC, which is the basis of initiatives such as "4 per 1000" (Minasny et al., 2017). However,
most of this evidence comes from temperate Europe, North America and China; the combined effects of
steep altitudinal gradients and recent land-use change in Central Asian mountains have received much
less attention.

**2.2 Digital soil mapping of SOC stocks**

Digital soil mapping has become the main approach for producing spatially continuous SOC information.
Following the *scorpan* framework, DSM relates soil observations to environmental covariates that
represent soil-forming factors, such as terrain derivatives, climate surfaces and remote-sensing
indices (McBratney et al., 2003). Early applications relied mainly on regression and geostatistics,
whereas recent studies have increasingly used machine-learning algorithms, particularly random forest
(Minasny et al., 2013; Wadoux et al., 2020). These algorithms handle non-linear relationships and many
covariates, and they often achieve higher accuracy than linear models. Nevertheless, several
methodological problems persist. First, many SOC maps report carbon concentration rather than stock,
because bulk density and coarse fragments are rarely measured (Minasny et al., 2013). Second, model
accuracy is often evaluated with random cross-validation, which may overestimate performance when
samples are spatially clustered (Wadoux et al., 2020; Meyer & Pebesma, 2021). Third, uncertainty is
still not reported in many studies, although it is essential for users of the maps.

At the global scale, SoilGrids provides 250 m predictions of SOC with quantified uncertainty (Hengl et
al., 2017; Poggio et al., 2021). These products are valuable where local data are absent. However, their
accuracy depends on the density of training profiles, and the authors acknowledge large prediction
intervals in poorly sampled regions (Poggio et al., 2021). In mountain terrain, where SOC can change
within a few hundred metres, a 250 m grid cannot capture the local variability that matters for land
management.

**2.3 SOC information in Kazakhstan**

In Kazakhstan, knowledge of soil carbon is based mainly on Soviet-era soil surveys and on a limited
number of recent site studies. Yapiyev et al. (2018) ⚠ compiled topsoil physical and chemical data along
a north–south gradient of the country but noted that conclusions about carbon cycling rest on few sites.
In the Almaty region, recent GIS-based work has mapped soil fertility indicators, including organic
carbon content, on agricultural land [Author, 2023 ⚠]. These studies provide useful baseline data.
However, they focus on carbon concentration in cropland topsoils and do not estimate carbon stocks or
their uncertainty across whole catchments. The government has also announced plans for a national
digital map of soil carbon in agricultural soils, which shows the policy demand for such information
[cite official source].

**Research gap**

Although DSM methods for SOC are well established internationally (Minasny et al., 2013; Wadoux et
al., 2020) and global maps are available (Poggio et al., 2021), no study has yet produced a
field-validated, high-resolution map of SOC stocks, with quantified uncertainty, for a mountain
catchment in south-eastern Kazakhstan. In particular, little is known about how SOC stocks change along
the altitudinal gradient of the Ile Alatau and how land use modifies this pattern. This study addresses
this gap in the Kaskelen River basin.

*(≈ 800 words; 11 sources — add 2–3 Central Asian mountain studies to strengthen Theme 1.)*

### Exercise 3 — three gap statements (Module 5, slide 14)

1. "**Few studies have examined** SOC stocks, rather than SOC concentrations, in the mountain catchments
   of south-eastern Kazakhstan."
2. "**Most previous studies have focused on** cropland topsoils in the plains; **however,** the mountain
   meadow, forest and foothill zones of the Ile Alatau **have received less attention.**"
3. "**No study has yet combined** field-measured bulk density, machine-learning prediction and spatial
   uncertainty assessment to map SOC stocks in a Kazakh river basin."

---

## Sources used to find Kazakhstan-specific literature (verify before citing)
- [Soil fertility assessment of agricultural land in the Almaty region using GIS technologies (KazNU)](https://bulletin-geography.kaznu.kz/index.php/1-geo/en/article/view/1249)
- [Top soil physical and chemical properties in Kazakhstan across a north–south gradient (PMC)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6233482/)
- [Kazakhstan to develop digital carbon content map for agricultural soils (TV BRICS)](https://tvbrics.com/en/news/kazakhstan-to-develop-digital-carbon-content-map-for-agricultural-soils/)
- [Digital soil mapping in Kazakhstan's foothills (CET Journal, 2024)](https://cetjournal.it/cet/24/109/077.pdf)
