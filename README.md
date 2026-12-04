# Russian Crime Victimization Survey (RCVS)
[![](https://img.shields.io/badge/rcvs.enforce.spb.ru-FF8C00)](https://rcvs.enforce.spb.ru) &nbsp;&nbsp;&nbsp; 
[![Paper-publication](https://img.shields.io/badge/Scientific-Data-darkred)](https://www.nature.com/articles/s41597-026-08598-x) &nbsp;&nbsp;&nbsp; [![](https://img.shields.io/badge/10.2139/ssrn.6418058-blue?logo=ssrn)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6418058) &nbsp;&nbsp;&nbsp; [![Dataverse](https://img.shields.io/badge/Dataverse-10.7910/DVN/ISMDV5-firebrick)](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/ISMDV5) &nbsp;&nbsp;&nbsp; ![R](https://img.shields.io/badge/R-4.0+-blue) &nbsp;&nbsp;&nbsp; [![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/) 

[Русская версия](README.ru.md)

This replication package accompanies [the paper](https://doi.org/10.1038/s41597-026-08598-x). It documents steps to prepare a pooled dataset, and produces figures in the paper about RCVS.

The Russian Crime Victimization Survey (RCVS): harmonized pooled data from three nationally representative cross-sections (2018, 2021, 2024) and a longitudinal component (2021–2024). The RCVS is the only repeated nationwide victimization survey in Russia.

— The survey is conducted triennially (every three years) and is representative at the national level.

— The target population includes the entire adult population of Russia, regardless of citizenship status.

— The survey is administered via telephone using the CATI mode (Computer-Assisted Telephone Interviewing).

— Each cross-section wave employs Random Digit Dialing (RDD).

— The sample includes both victims and non-victims of crime.

— Across the three waves (2018, 2021, 2024), a total of 42,572 respondents were interviewed, with 3,456 re-interviewed as part of a panel (longitudinal) sample (2021–2024).

### Questionnaire and Screening Logic

<div align="center" width="60%">
    <img src="figures/rcvs_flow.png" alt="Questionnaire and screening logic" />
</div>
<br>

<br>

## Data

Underlying RCVS data are available in three Harvard Dataverse repositories. This repository already contains copy of needed datasets from these repositories.

— [Russian Crime Victimization Survey 2018](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/C2OTH9)

— [Russian Crime Victimization Survey 2021](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/SGRQTI)

— [Russian Crime Victimization Survey 2024](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/WMO7Y2)

This replication package produces a pooled dataset, also available on Harvard Dataverse:

— [Russian Crime Victimization Survey: Pooled Cross-Sections 2018, 2021, 2024, and Panel 2021–2024](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/ISMDV5)

## Paper

See data descriptor: [https://doi.org/10.1038/s41597-026-08598-x](https://www.nature.com/articles/s41597-026-08598-x). It contains a detailed description of the survey methodology, including internal and external validation, the procedure for calculating post-stratification weights for the cross-sectional subsample, and the correction for non-response bias (attrition) in the panel sample.

## Usage Notes

The replication package recreates a harmonized pooled dataset that combines 2018-2024. It saves the resulting dataset in various formats and accompanying codebooks in `/results` folder. It also recreates figures used in the paper and saves them into `/figures` folder.

Rendering the HTML codebooks requires pandoc ≥ 2.8. It is bundled with RStudio; when the code is run from the base R GUI or `Rscript`, the master script installs a local copy via the R package [`pandoc`](https://cran.r-project.org/package=pandoc) (an internet connection is required on the first run).

### Quick start

This will download the archive of this repository, unzip it into the folder `rcvs-main`, and replicate the code.

``` r
download.file(url = "https://github.com/irlcode/RCVS/archive/master.zip", destfile = "rcvs.zip")
unzip(zipfile = "rcvs.zip")
source("RCVS-main/code/00_master_script.R")
```

### Manual

1.  Download the repository: scroll up, find and click green button `<>Code` -\> `Download ZIP`. Download and unzip.
2.  Run `00_master_script.R` within `/code` folder.

It will sequentially execute scripts to preprocess and merge datasets, and then reproduce the figures from the outputted dataset.

### Partially reproducible scripts

Several scripts used for preparing survey weights and raking are not fully reproducible due to data limitations. We publish them in the folder `04_non_reproducible`. Scripts for processing official Rosstat data used for bias estimation and weighting.

— Demographics: `04a_extract_age_rural_region_distributions.r` and `04b_extract_educ_distribution.R` extract population moments from Rosstat [yearbooks](https://rosstat.gov.ru/compendium/document/13284) and the [2020 Census](https://rosstat.gov.ru/vpn/2020/Tom3_Obrazovanie) to compute post-stratification weights.

— CMLC (KOUZH): `04c_prepare_kouzh_data.r` processes the [Comprehensive Monitoring of Living Conditions (2018–2024)](https://rosstat.gov.ru/itog_inspect). Due to the prohibitive size of raw files, we provide the processed outputs in `data/auxdata/`.

— Panel Attrition: `04e_define...` and `04f_compute...` handle attrition corrections between 2021 and 2024. Contact propensity estimation requires survey paradata (call attempts), which are currently non-public.

## Victimization trends

These figures from the paper are produced by script `code/02_produce_figures.R`:

#### Dynamics of Victimization in Russia, 2018–2024

<div align="center" width="60%">
    <img src="figures/prevalence_plot.png" alt="Line plot of dynamics of Victimization in Russia, 2018–2024" />
</div>
<br>

#### Annual Adult Victimization by Crime Types in Russia over 2018–2024

<div align="center" width="60%">
    <img src="figures/crimetype_plot.png" alt="Line plot of Annual Adult Victimization by Crime Types in Russia over 2018–2024" />
</div>
<br>

#### Crime-type transitions among re-victimized respondents, 2021 → 2024

The re-victimization rate for 2021–2024 is 31.8%: this is the share of 2021 victims who were victimized again, calculated only among respondents re-interviewed in the 2024 follow-up survey. Of all panel respondents, 7.6% reported victimization in both waves.

<div align="center" width="60%">
    <img src="figures/revictimization_transitions_short.png" alt="Crime-type transitions among re-victimized respondents, 2021 → 2024" />
</div>
<br>


## Structure of repository

``` bash
├── code
│   ├── 00_master_script.R
│   ├── 01a_gather_repeated_crosssections.R
│   ├── 01b_gather_panel.R
│   ├── 01c_attach_deflators.R
│   ├── 01d_attach_panel_weights.R
│   ├── 01e_export_data.R
│   ├── 01f_prepare_english_version.R
│   ├── 01g_rendering_codebooks.R
│   ├── 02_produce_figures.R
│   ├── 03_power_analysis.R
│   ├── 04_non_reproducible
│   │   ├── 04a_extract_age_rural_region_distributions.r
│   │   ├── 04b_extract_educ_distribution.R
│   │   ├── 04c_prepare_kouzh_data.r
│   │   ├── 04d_raking_weights_for_crosssection.r
│   │   ├── 04e_define_final_dispositions_codes.R
│   │   └── 04f_compute_weights_for_cohort.r
│   └── aux_code
│       ├── codebook_pooled_data_eng.Rmd
│       ├── codebook_pooled_data_rus.Rmd
│       ├── codebook_variables_changes_eng.Rmd
│       ├── codebook_variables_changes_rus.Rmd
│       ├── img
│       │   ├── eusp_logo_eng.png
│       │   ├── eusp_logo.png
│       │   ├── ipp_logo_eng.png
│       │   └── ipp_logo.png
│       └── R_function_ci4prev.r
├── data
│   ├── auxdata
│   │   ├── computed_panel_weights_13mar26.rdata
│   │   ├── computed_raking_weights_11aug26.rdata
│   │   ├── federal_district_population_educ.csv
│   │   ├── federal_district_population_sex_agegroup_yearly.csv
│   │   ├── kouzh_18_20_22_24_5sep25.rdata
│   │   ├── kouzh_victim_24.rdata
│   │   ├── official_crime_rate.xlsx
│   │   ├── region_educ_population_census.csv
│   │   ├── region_rural_yearly.csv
│   │   ├── region_sex_age_rural_yearly_population_2018_2024.csv
│   │   └── region_sex_age_yearly_population_2018_2024.csv
│   ├── rcvs_2018_dataset_2026-08-11.Rds
│   ├── rcvs_2021_dataset_2026-08-11.Rds
│   ├── rcvs_panel_2024_2026-03-14.Rds
│   ├── rcvs_rdd_2024_2026-08-11.Rds
│   └── supplementary_data
│       ├── all_var_names_fixed.csv
│       ├── codebook_all_waves_eng.csv
│       ├── codebook_all_waves_rus.csv
│       ├── codebook_panels_eng.csv
│       ├── english_version
│       │   ├── all_waves_values.xlsx
│       │   ├── all_waves_variables.xlsx
│       │   ├── panels_values.xlsx
│       │   ├── panels_variables.xlsx
│       │   └── rcvs_regions_iso_keys.xlsx
│       ├── key_pairs_panel.csv
│       ├── key_pairs_rdd.csv
│       ├── panels_var_names_fixed.csv
│       └── qof_changes.csv
├── figures
│   ├── age_plot.png
│   ├── crimetype_plot.png
│   ├── poststratification_summary.png
│   ├── prevalence_plot.png
│   ├── rbc_logo_upscaled.png
│   ├── rcvs_flow.png
│   ├── revictimization_transitions_full.png
│   ├── revictimization_transitions_short.png
│   ├── summary_table.png
│   ├── tochno_st_logo.png
│   └── ru
│       ├── age_plot_ru.png
│       ├── crimetype_plot_ru.png
│       ├── prevalence_plot_ru.png
│       ├── rcvs_flow_rus.png
│       └── revictimization_transitions_short_ru.png
├── CITATION.cff
├── LICENCE
├── README.md
├── README.ru.md
└── results
```

## ToDo and Known Deficiencies

-   [ ] Computing weights for combining the 2024 refreshment (cross-sectional) and panel samples ([Watson, 2014](https://ojs.ub.uni-konstanz.de/srm/article/view/5818), [Watson, Lynn, 2021](https://onlinelibrary.wiley.com/doi/abs/10.1002/9781119376965.ch1)).
-   [ ] Calculating wave-specific post-stratification weights for each cross-sectional sample instead of a unified approach (partially addressed for 2018: rural/urban margin added) (https://github.com/irlcode/RCVS/issues/2)
-   [ ] Improving weight trimming and moving beyond rule-based approaches ([Cole, Herman, 2008](https://academic.oup.com/aje/article-abstract/168/6/656/88658?redirectedFrom=fulltext), [Battaglia et al. 2009](https://www.surveypractice.org/article/2953-practical-considerations-in-raking-survey-data), [Chen et al., 2017](https://projecteuclid.org/journals/statistical-science/volume-32/issue-2/Approaches-to-Improving-Survey-Weighted-Estimates/10.1214/17-STS609.full)). 
-   [ ] Explain the divergence from the Russian Social Survey ([RSS](https://www.russiansocialsurvey.ru); [Andreenkova, Andreenkov, 2026](https://www.socis.isras.ru/en/article/11144)) (https://github.com/irlcode/RCVS/issues/1)

## Licence

<a rel="license" href="https://creativecommons.org/licenses/by/4.0/"><img src="https://i.creativecommons.org/l/by/4.0/88x31.png" alt="Creative Commons License" style="border-width:0"/></a><br /> Creative Commons License Attribution 4.0 International (CC BY 4.0).

## Citation

Please cite as:

> Kuchakov, R., Serebrennikov, D., Bobrikov, D., Knorre, A., & Skougarevskiy, D. (2026). Russian Crime Victimization Survey: Pooled Cross-Sections and a Longitudinal Panel, 2018–2024. Scientific Data. <https://doi.org/10.1038/s41597-026-08598-x>

``` tex
@article{kuchakov2026rcvs,
  author  = {Kuchakov, Ruslan and Serebrennikov, Dmitriy and Bobrikov, Dmitrii and Knorre, Alex and Skougarevskiy, Dmitriy},
  title   = {{R}ussian {C}rime {V}ictimization {S}urvey: {P}ooled cross-sections and a longitudinal panel, 2018--2024},
  journal = {Scientific Data},
  year    = {2026},
  doi     = {10.1038/s41597-026-08598-x},
  url     = {https://doi.org/10.1038/s41597-026-08598-x}
}
```

## Contacts

Ruslan Kuchakov, [rkuchakov@eu.spb.ru](mailto:rkuchakov@eu.spb.ru)

## Media Coverage

- <a href="https://www.rbc.ru/society/14/04/2026/69d8bc3c9a79473ded8b0d1b?utm_referrer=https%3A%2F%2Fwww.google.com%2F" target="_blank"><img src="figures/rbc_logo_upscaled.png" alt="RBC" width="36" height="36" /></a> РБК, «Европейский университет измерил уровень «скрытой» преступности в России» (Апрель, 2026): https://www.rbc.ru/society/14/04/2026/69d8bc3c9a79473ded8b0d1b

- <a href="https://tochno.st/materials/skolko-liudei-stanoviatsia-zertvami-prestuplenii-i-kakaia-cast-prestupnosti-ne-ucityvaetsia-v-oficialnoi-statistike" target="_blank"><img src="figures/tochno_st_logo.png" alt="tochno.st" width="36" height="36"  /></a> Если быть точным, «Сколько людей становятся жертвами преступлений и какая часть преступности не учитывается в официальной статистике» (Май, 2026): https://tochno.st/materials/skolko-liudei-stanoviatsia-zertvami-prestuplenii-i-kakaia-cast-prestupnosti-ne-ucityvaetsia-v-oficialnoi-statistike

## Further reading
- Кучаков, Серебренников и др. (2026) Виктимизация в России: методологические аспекты исследования. Социология: 4М, 35(3). [https://doi.org/10.19181/4m.2026.35.3.4](https://www.soc4m.ru/index.php/soc4m/article/view/QISPOB) 
- Серебренников, Кучаков и др. (2026) Виктимизация в России: долгосрочные тренды преступности. Экономическая социология, 27(4). [ https://doi.org/10.17323/1726-3247-2026-4-12-54](https://ecsoc.hse.ru/ru/article/view/43062) 
- Кучаков, Серебренников (2026) Что такое жертва? Концептуализация виктимизации в опросах. SocArXiv. [https://doi.org/10.31235/osf.io/k8yz7_v3](https://osf.io/preprints/socarxiv/k8yz7_v3) / [Глава в монографии](https://aletheia.spb.ru/tproduct/478591994-609857702303-sovremennaya-rossiiskaya-deviantologiya).
- Серебренников, Титаев (2022) Динамика преступности и виктимизации в России 2018–2021 гг. Результаты второго виктимизационного опроса. ИПП ЕУСПб. [https://enforce.spb.ru/images/rcvs_2021_block_online.pdf](https://enforce.spb.ru/images/rcvs_2021_block_online.pdf)
- Веркеев, Волков и др. (2019) Как изучать жертв преступлений? Мониторинг общественного мнения: экономические и социальные перемены, 2. [https://doi.org/10.14515/monitoring.2019.2.01](https://www.monitoringjournal.ru/index.php/monitoring/article/view/632) 
- Титаев (2019) Насильственная преступность в России: жертвы и преступления. ИПП ЕУСПб. [https://enforce.spb.ru/images/official_victimization_online.pdf](https://enforce.spb.ru/images/official_victimization_online.pdf)
- Кнорре, Титаев (2018) Преступность и виктимизация в России. Результаты всероссийского виктимизационного опроса. ИПП ЕУСПб. [https://enforce.spb.ru/images/analytical_review/irl_rcvs_memo_29.10.pdf](https://enforce.spb.ru/images/analytical_review/irl_rcvs_memo_29.10.pdf)
