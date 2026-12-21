# Spatial Pattern and Predictors of Malaria in Ethiopia: Application of Auto Logistics Regression

[![DOI](https://shields.io)](https://doi.org)
[![Journal](https://shields.io)](https://plos.org)
[![License: CC BY 4.0](https://shields.io)](http://creativecommons.org)

**Authors:** Yamral M. Warkaw, Aweke A. Mitku, Melkamu A. Zeru*, and Muluwerk Ayele  
**Published in:** *PLOS ONE*, Volume 17, Issue 5, e0268186 (May 20, 2022)  
**Paper Link:** [Read Full Article (Open Access)](https://doi.org)

---

## 📌 Overview
Malaria remains a major cause of morbidity and mortality in Ethiopia, where transmission is heavily influenced by geography, altitude, climate, and socioeconomic conditions. Standard logistic regression models often overlook spatial autocorrelation among neighboring regions, leading to biased estimates. This study applies **exploratory spatial data analysis (ESDA)** and a **spatial autologistic binary regression model** to identify geographic clusters and key socioeconomic, demographic, and environmental predictors of malaria across Ethiopia.

## 📊 Data Source & Sample
* **Dataset:** Ethiopia Malaria Indicator Survey 2015 (**EMIS-2015**), collected across **555 enumeration areas (EAs)** using a two-stage cluster probability sampling design.
* **Study Population:** A nationally representative weighted sample of **15,239 individuals** tested via Rapid Diagnostic Tests (RDTs) at altitudes below 2,500 meters above sea level (2,876 malaria-positive cases; 67.84% in rural households).
* **Data Access:** Underlying survey data are available via the Ethiopian Central Statistical Agency and [The Malaria Surveys Portal](https://malariasurveys.org).

## 🛠️ Methodology & Tools
* **Spatial Autocorrelation & Clustering:** 
  * **Global Moran’s $I$ & Moran Scatter Plots:** Evaluated overall spatial dependence across regions.
  * **Getis-Ord $Gi^*$ Hotspot Analysis:** Identified statistically significant high-risk (hotspot) and low-risk (cold spot) clusters.
  * **Local Indicators of Spatial Association (LISA):** Mapped local spatial clusters (HH, LL) and spatial outliers (HL, LH).
* **Statistical Modeling:** Spatial **Autologistic Binary Regression** incorporating an inverse-distance weighted spatial autocovariate term ($Autocov_i$) to account for residual spatial dependence, evaluated via Likelihood Ratio (LR) tests and ROC curves.
* **Software Used:**
  * **R Software:** Autologistic regression modeling, backward variable selection, and statistical inference.
  * **ArcGIS:** Spatial autocorrelation, hotspot mapping, LISA clustering, and spatial interpolation.

---

## 🗺️ Visual Results & Spatial Analysis

### Spatial Distribution of Malaria RDT Results
![Fig 1. Spatial distribution of malaria test in Ethiopia, from EMIS 2015](images/fig1-malaria-spatial-distribution.png)
*Fig. 1: Enumeration-area distribution of positive (green) and negative (red) malaria rapid diagnostic test (RDT) results across Ethiopian regions.*

### Getis-Ord $Gi^*$ Hotspot Analysis
![Fig 2. Hotspot analysis of malaria diagnosis test, from EMIS 2015](images/fig2-malaria-hotspot-analysis.png)
*Fig. 2: Spatial hotspot (red) and cold spot (blue) clustering of malaria incidence across Ethiopia.*

### Local Moran’s $I$ (LISA) Spatial Clustering
![Fig 3. Spatial clustering of malaria in Ethiopia based on the Local Moran's I statistic, from EMIS 2015](images/fig3-local-morans-clustering.png)
*Fig. 3: Local spatial autocorrelation clusters showing High-High (HH) hotspots, Low-Low (LL) cold spots, and spatial outliers (HL/LH).*

### Predicted Spatial Effects (Autocovariate Distribution)
![Fig 4. Predicted spatial effects from the malaria case in Ethiopia, from EMIS 2015](images/fig4-predicted-spatial-effects.png)
*Fig. 4: Smoothed spatial distribution of the autocovariate term representing residual spatial risk across Ethiopia.*

---

## 🔍 Key Findings
* **Significant Spatial Clustering:** Incorporating the spatial autocovariate term significantly improved model fit ($\text{AOR} = 3.841, 95\%\text{ CI: } 3.120\text{–}4.727, p = 0.001$). High-risk clusters were concentrated in **Gambela** ($\text{AOR} = 52.55$) and **Benishangul-Gumuz** ($\text{AOR} = 34.95$), whereas urban centers like **Addis Ababa** ($\text{AOR} = 0.057$) and **Dire Dawa** ($\text{AOR} = 0.064$) had substantially lower odds compared to Tigray.
* **Altitude & Residence:** Every 1-meter increase in altitude reduced the odds of a positive RDT by **1.6%** ($\text{AOR} = 0.984$). Urban residents had a **28.3% lower risk** ($\text{AOR} = 0.717$) than rural residents.
* **Housing Conditions:** Poor housing materials strongly increased malaria risk—households with **soil floors** ($\text{AOR} = 29.82$) or **wood plank floors** ($\text{AOR} = 17.62$) had drastically higher odds than those with cement floors, and **metal/tin** ($\text{AOR} = 6.52$) or **thatched roofs** ($\text{AOR} = 5.67$) carried higher risk than ceramic roofs.
* **Preventive & Environmental Factors:**
  * Using **protected anti-mosquito bed nets** reduced malaria odds by **34.7%** ($\text{AOR} = 0.653$), whereas unprotected nets offered no significant protection.
  * Relying on **surface water** ($\text{AOR} = 1.21$) or **tanker water** ($\text{AOR} = 1.38$) increased malaria odds compared to protected water sources.
  * **Males** had higher odds of testing positive ($\text{AOR} = 2.401$) than females, while older age was associated with lower malaria risk ($\text{AOR} = 0.176$).

## 📝 Citation
If you use this research, methodology, or findings in your work, please cite:

```bibtex
@article{Derebe2022Spatial,
  title={Spatial pattern and predictors of malaria in Ethiopia: Application of auto logistics regression},
  author={Warkaw, Yamral M. and Mitku, Aweke A. and Zeru, Melkamu A. and Ayele, Muluwerk},
  journal={PLOS ONE},
  volume={17},
  number={5},
  pages={e0268186},
  year={2022},
  publisher={Public Library of Science},
  doi={10.1371/journal.pone.0268186}
}
