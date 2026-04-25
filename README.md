**🪱 Soil-Transmitted Helminths (STH) Prevalence Analysis – Nepal**
**🔍 Overview**
This repository contains R scripts and analytical workflows for estimating the prevalence and intensity of soil-transmitted helminth (STH) infections among primary school children in Nepal. The analysis applies survey-weighted methods to account for the national stratified sampling design and supports evaluation of the deworming programme.

**🎯 Objectives**
	Estimate national and sub-national prevalence of STH infections 
	Assess infection intensity (light, moderate, heavy) 
	Examine associations with demographic and WASH variables 
	Ensure reproducible and transparent analysis 

**🧪 Methods**
Study Design
	Two-stage stratified sampling: 
	Stratification by province and ecological zone (Mountain, Hill, Terai) 
	Selection of districts → schools → Grade 3 students 
	Sample designed to be nationally representative 

**Laboratory Method**
	Stool samples processed using the Kato-Katz technique 
	Egg counts reported as eggs per gram (EPG) of stool 

**Statistical Analysis**
Analysis performed in R using the survey package.
	Survey design accounts for: 
	Sampling weights 
	Stratification 
	Clustering (school level) 
	Weighted prevalence estimated using: 
p ̂=(∑w_i y_i)/(∑w_i )
	Where: 
	w_i= sampling weight 
	y_i= infection status (positive/negative) 
	Key functions: 
	svymean() → prevalence estimation 
	svyby() → subgroup analysis 

Infection Intensity Classification
Based on World Health Organization thresholds:
Parasite	Light	Moderate	Heavy
Ascaris	1–4,999 EPG	5,000–49,999	≥50,000
Trichuris	1–999	1,000–9,999	≥10,000
Hookworm	1–1,999	2,000–3,999	≥4,000

**📁 Repository Structure**
├── R/
│   ├── data_analysis_sth.R
│   ├── chissquaretest.R
│   ├── Prevalence weight and cluster adjusted.R 
│   ├── Univariate_analysis.R 
│   ├── multivariable logistic regression.R
├── README.md

🔒 Data Availability
	Original survey data are not publicly available due to confidentiality and ethical considerations 
	Access to full data may be granted upon request with appropriate approvals 

**▶️ How to Run**
	Clone the repository 
	Open scripts in RStudio (optional)
	Run in sequence: 
	data_analysis_sth.R
	chissquaretest.R
	Prevalence weight and cluster adjusted.R 
	Univariate_analysis.R Outputs will be saved in /output 

**📈 Key Outputs**
	Weighted prevalence of: 
	Any STH infection 
	Species-specific infection (Ascaris, Trichuris, Hookworm) 
	Disaggregated estimates by: 
	Province 
	Ecological zone 
	School type / WASH indicators 

**🌍 Programmatic Relevance**
Findings support:
	National deworming programme evaluation 
	Evidence-based decisions on treatment frequency 
	Monitoring progress toward STH control targets
