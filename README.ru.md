# Всероссийский опрос жертв преступлений (RCVS)
[![](https://img.shields.io/badge/rcvs.enforce.spb.ru-FF8C00)](https://rcvs.enforce.spb.ru) &nbsp;&nbsp;&nbsp; 
[![Paper-publication](https://img.shields.io/badge/Scientific-Data-darkred)](https://www.nature.com/articles/s41597-026-08598-x) &nbsp;&nbsp;&nbsp; [![](https://img.shields.io/badge/10.2139/ssrn.6418058-blue?logo=ssrn)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6418058) &nbsp;&nbsp;&nbsp; [![Dataverse](https://img.shields.io/badge/Dataverse-10.7910/DVN/ISMDV5-firebrick)](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/ISMDV5) &nbsp;&nbsp;&nbsp; ![R](https://img.shields.io/badge/R-4.0+-blue) &nbsp;&nbsp;&nbsp; [![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/) 

[English version](README.md)

Этот пакет для воспроизведения результатов сопровождает [статью](https://doi.org/10.1038/s41597-026-08598-x). Он описывает шаги подготовки объединённого массива данных и воспроизводит рисунки из статьи о RCVS.

Всероссийский опрос жертв преступлений (Russian Crime Victimization Survey, RCVS) — гармонизированные объединённые данные трёх общенациональных репрезентативных кросс-секционных волн (2018, 2021, 2024) и лонгитюдного компонента (2021–2024). RCVS — единственный регулярный общероссийский виктимизационный опрос.

— Опрос проводится раз в три года и репрезентативен на общенациональном уровне.

— Генеральная совокупность — всё взрослое население России независимо от гражданства.

— Опрос проводится по телефону методом CATI (Computer-Assisted Telephone Interviewing).

— В каждой кросс-секционной волне используется случайная генерация телефонных номеров (Random Digit Dialing, RDD).

— В выборку входят как жертвы, так и не-жертвы преступлений.

— В трёх волнах (2018, 2021, 2024) опрошено в общей сложности 42 572 респондента, из них 3 456 опрошены повторно в рамках панельной (лонгитюдной) выборки (2021–2024).

### Анкета и логика скрининга

<div align="center" width="60%">
    <img src="figures/ru/rcvs_flow_rus.png" alt="Схема анкеты и логики скрининга" />
</div>
<br>

<br>

## Данные

Исходные данные RCVS доступны в трёх репозиториях Harvard Dataverse. Копии необходимых массивов из этих репозиториев уже включены в данный репозиторий.

— [Russian Crime Victimization Survey 2018](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/C2OTH9)

— [Russian Crime Victimization Survey 2021](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/SGRQTI)

— [Russian Crime Victimization Survey 2024](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/WMO7Y2)

Пакет создаёт объединённый массив данных, который также доступен на Harvard Dataverse:

— [Russian Crime Victimization Survey: Pooled Cross-Sections 2018, 2021, 2024, and Panel 2021–2024](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/ISMDV5)

## Статья

См. описание данных (data descriptor): [https://doi.org/10.1038/s41597-026-08598-x](https://www.nature.com/articles/s41597-026-08598-x). В нём подробно описаны методология опроса, включая внутреннюю и внешнюю валидацию, процедура расчёта постстратификационных весов для кросс-секционной выборки и поправка на выбытие респондентов (attrition) в панельной выборке.

## Как пользоваться

Пакет воссоздаёт гармонизированный объединённый массив данных за 2018–2024 гг. Итоговый массив в нескольких форматах и сопровождающие его кодбуки сохраняются в папку `/results`. Также воспроизводятся рисунки из статьи, которые сохраняются в папку `/figures`.

Для сборки HTML-кодбуков нужен pandoc версии 2.8 или выше. Он входит в состав RStudio; при запуске кода из базового GUI R или через `Rscript` мастер-скрипт сам установит локальную копию с помощью R-пакета [`pandoc`](https://cran.r-project.org/package=pandoc) (при первом запуске нужен доступ в интернет).

### Быстрый старт

Код ниже скачает архив репозитория, распакует его в папку `rcvs-main` и запустит воспроизведение.

``` r
download.file(url = "https://github.com/irlcode/RCVS/archive/master.zip", destfile = "rcvs.zip")
unzip(zipfile = "rcvs.zip")
source("RCVS-main/code/00_master_script.R")
```

### Вручную

1.  Скачайте репозиторий: нажмите кнопку `<>Code` -\> `Download ZIP` вверху страницы, скачайте и распакуйте архив.
2.  Запустите `00_master_script.R` из папки `/code`.

Скрипт последовательно выполнит предобработку и объединение массивов, а затем воспроизведёт рисунки по итоговому массиву.

### Частично воспроизводимые скрипты

Некоторые скрипты, использованные для расчёта весов и калибровки (raking), невозможно полностью воспроизвести из-за ограничений доступа к данным. Мы публикуем их в папке `04_non_reproducible`. Это скрипты обработки официальных данных Росстата, использованных для оценки смещений и взвешивания.

— Демография: `04a_extract_age_rural_region_distributions.r` и `04b_extract_educ_distribution.R` извлекают характеристики населения из [бюллетеней Росстата](https://rosstat.gov.ru/compendium/document/13284) и [Всероссийской переписи населения 2020 г.](https://rosstat.gov.ru/vpn/2020/Tom3_Obrazovanie) для расчёта постстратификационных весов.

— КОУЖ: `04c_prepare_kouzh_data.r` обрабатывает данные [Комплексного наблюдения условий жизни населения (2018–2024)](https://rosstat.gov.ru/itog_inspect). Исходные файлы слишком велики, поэтому мы приводим обработанные результаты в папке `data/auxdata/`.

— Выбытие из панели: `04e_define...` и `04f_compute...` рассчитывают поправку на выбытие респондентов между 2021 и 2024 гг. Для оценки вероятности контакта нужны параданные опроса (попытки дозвона), которые пока не опубликованы.

## Тренды виктимизации

Эти рисунки из статьи создаются скриптом `code/02_produce_figures.R`:

#### Динамика виктимизации в России, 2018–2024 гг.

<div align="center" width="60%">
    <img src="figures/ru/prevalence_plot_ru.png" alt="Линейный график динамики виктимизации в России, 2018–2024 гг." />
</div>
<br>

#### Годовой уровень виктимизации взрослого населения России по типам преступлений, 2018–2024 гг.

<div align="center" width="60%">
    <img src="figures/ru/crimetype_plot_ru.png" alt="Линейный график годового уровня виктимизации взрослого населения России по типам преступлений, 2018–2024 гг." />
</div>
<br>

#### Переходы между типами преступлений у респондентов, повторно ставших жертвами, 2021 → 2024

Уровень повторной виктимизации за 2021–2024 гг. составляет 31,8%: это доля жертв 2021 г., которые снова стали жертвами преступления; она рассчитана только среди респондентов, повторно опрошенных в 2024 г. Среди всех респондентов панели о виктимизации в обеих волнах сообщили 7,6%.

<div align="center" width="60%">
    <img src="figures/ru/revictimization_transitions_short_ru.png" alt="Переходы между типами преступлений у респондентов, повторно ставших жертвами, 2021 → 2024" />
</div>
<br>


## Структура репозитория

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

## Планы и известные недостатки

-   [ ] Расчёт весов для объединения кросс-секционной выборки 2024 г. и панельной выборки ([Watson, 2014](https://ojs.ub.uni-konstanz.de/srm/article/view/5818), [Watson, Lynn, 2021](https://onlinelibrary.wiley.com/doi/abs/10.1002/9781119376965.ch1)).
-   [ ] Расчёт отдельных постстратификационных весов для каждой кросс-секционной волны вместо единого подхода (частично решено для 2018 г.: добавлено распределение по типу поселения город/село) (https://github.com/irlcode/RCVS/issues/2)
-   [ ] Совершенствование усечения весов и отказ от подходов, основанных на фиксированных правилах ([Cole, Herman, 2008](https://academic.oup.com/aje/article-abstract/168/6/656/88658?redirectedFrom=fulltext), [Battaglia et al. 2009](https://www.surveypractice.org/article/2953-practical-considerations-in-raking-survey-data), [Chen et al., 2017](https://projecteuclid.org/journals/statistical-science/volume-32/issue-2/Approaches-to-Improving-Survey-Weighted-Estimates/10.1214/17-STS609.full)). 
-   [ ] Объяснить расхождение с результатами Российского социального исследования ([РСИ](https://www.russiansocialsurvey.ru); [Андреенкова, Андреенков, 2026](https://www.socis.isras.ru/en/article/11144)) (https://github.com/irlcode/RCVS/issues/1)

## Лицензия

<a rel="license" href="https://creativecommons.org/licenses/by/4.0/"><img src="https://i.creativecommons.org/l/by/4.0/88x31.png" alt="Creative Commons License" style="border-width:0"/></a><br /> Creative Commons Attribution 4.0 International (CC BY 4.0).

## Как цитировать

При использовании данных просим ссылаться на статью:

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

## Контакты

Руслан Кучаков, [rkuchakov@eu.spb.ru](mailto:rkuchakov@eu.spb.ru)

## В СМИ

- <a href="https://www.rbc.ru/society/14/04/2026/69d8bc3c9a79473ded8b0d1b?utm_referrer=https%3A%2F%2Fwww.google.com%2F" target="_blank"><img src="figures/rbc_logo_upscaled.png" alt="РБК" width="36" height="36" /></a> РБК, «Европейский университет измерил уровень «скрытой» преступности в России» (апрель 2026): https://www.rbc.ru/society/14/04/2026/69d8bc3c9a79473ded8b0d1b

- <a href="https://tochno.st/materials/skolko-liudei-stanoviatsia-zertvami-prestuplenii-i-kakaia-cast-prestupnosti-ne-ucityvaetsia-v-oficialnoi-statistike" target="_blank"><img src="figures/tochno_st_logo.png" alt="Если быть точным" width="36" height="36"  /></a> Если быть точным, «Сколько людей становятся жертвами преступлений и какая часть преступности не учитывается в официальной статистике» (май 2026): https://tochno.st/materials/skolko-liudei-stanoviatsia-zertvami-prestuplenii-i-kakaia-cast-prestupnosti-ne-ucityvaetsia-v-oficialnoi-statistike

## Дополнительная литература
- Кучаков, Серебренников и др. (2026) Виктимизация в России: методологические аспекты исследования. Социология: 4М, 35(3). [https://doi.org/10.19181/4m.2026.35.3.4](https://www.soc4m.ru/index.php/soc4m/article/view/QISPOB) 
- Серебренников, Кучаков и др. (2026) Виктимизация в России: долгосрочные тренды преступности. Экономическая социология, 27(4). [https://doi.org/10.17323/1726-3247-2026-4-12-54](https://ecsoc.hse.ru/ru/article/view/43062) 
- Кучаков, Серебренников (2026) Что такое жертва? Концептуализация виктимизации в опросах. SocArXiv. [https://doi.org/10.31235/osf.io/k8yz7_v3](https://osf.io/preprints/socarxiv/k8yz7_v3) / [Глава в монографии](https://aletheia.spb.ru/tproduct/478591994-609857702303-sovremennaya-rossiiskaya-deviantologiya).
- Серебренников, Титаев (2022) Динамика преступности и виктимизации в России 2018–2021 гг. Результаты второго виктимизационного опроса. ИПП ЕУСПб. [https://enforce.spb.ru/images/rcvs_2021_block_online.pdf](https://enforce.spb.ru/images/rcvs_2021_block_online.pdf)
- Веркеев, Волков и др. (2019) Как изучать жертв преступлений? Мониторинг общественного мнения: экономические и социальные перемены, 2. [https://doi.org/10.14515/monitoring.2019.2.01](https://www.monitoringjournal.ru/index.php/monitoring/article/view/632) 
- Титаев (2019) Насильственная преступность в России: жертвы и преступления. ИПП ЕУСПб. [https://enforce.spb.ru/images/official_victimization_online.pdf](https://enforce.spb.ru/images/official_victimization_online.pdf)
- Кнорре, Титаев (2018) Преступность и виктимизация в России. Результаты всероссийского виктимизационного опроса. ИПП ЕУСПб. [https://enforce.spb.ru/images/analytical_review/irl_rcvs_memo_29.10.pdf](https://enforce.spb.ru/images/analytical_review/irl_rcvs_memo_29.10.pdf)
