 <div align="center">

# 🌍 Nation Clustering

### Discovering patterns in countries through socioeconomic data

**Unsupervised Learning · Dimensionality Reduction · Country-Level Analysis**

</div>

---

## Overview

How similar are countries when we look beyond conventional classifications such as income groups and geographic regions?

This project explores that question using unsupervised machine learning on socioeconomic indicators from countries around the world. By combining measures of economic performance, infrastructure, living standards, labour markets, trade, and education, the analysis aims to identify groups of countries with similar socioeconomic characteristics.

Rather than relying on predefined classifications, the project investigates patterns that emerge directly from the data.

## Dataset

The analysis uses country-level data from the **World Bank's World Development Indicators (WDI)** for the year **2022**.

Eleven indicators are selected across different dimensions:

| Dimension | Indicators |
|---|---|
| Economic performance | GDP per capita, GDP growth |
| Macroeconomic conditions | Inflation, unemployment |
| Trade and investment | Trade as % of GDP, gross capital formation |
| Living standards | Life expectancy |
| Infrastructure and development | Urban population, internet usage, electricity access |
| Education | Secondary-school enrollment |

World Bank income groups and geographic regions are retained for interpreting the results, but are not used as input features during clustering.

## Methodology

### 1. Exploratory Data Analysis

The dataset is examined to understand:
- Distribution and summary statistics of each indicator.
- Missing values and their distribution.
- Outliers and skewness.
- Correlations and relationships between variables.

### 2. Data Preprocessing

The data is prepared for analysis through:
- Median imputation for missing values.
- Log transformation of GDP per capita to reduce skewness.
- Capping extreme observations at the 1st and 99th percentiles.
- Standardization using `StandardScaler`.

### 3. Correlation and Multicollinearity Analysis

Correlation analysis is used to identify relationships between socioeconomic indicators.

Variance Inflation Factors (VIF) are also calculated to investigate multicollinearity and potential redundancy among features. Although some development-related indicators exhibit correlation, all eleven features are retained to preserve the multidimensional nature of the analysis.

### 4. Principal Component Analysis (PCA)

PCA is applied to reduce dimensionality while retaining as much information as possible.

The first seven principal components explain approximately **90.2% of the total variance**.

The components capture different dimensions of socioeconomic variation:

- **PC1:** Broad socioeconomic development, associated with GDP per capita, internet usage, life expectancy, and electricity access.
- **PC2:** Investment and macroeconomic variation.
- **PC3:** Variation involving unemployment, economic growth, and education.
- **PC4:** Trade-related variation alongside macroeconomic differences.
- **PC5–PC7:** Additional variation involving education, investment, trade, inflation, and labour-market indicators.

This reduced representation provides a more compact view of the original dataset.

### 5. Clustering

Two clustering approaches are explored:

- **K-Means Clustering:** The number of clusters is investigated using inertia (elbow method) and silhouette scores.
- **Hierarchical Clustering:** Ward linkage is used to examine hierarchical relationships between countries.

The resulting clusters are studied through their socioeconomic profiles and compared with World Bank income groups and geographic regions to understand their characteristics.

## Key Observations

- A strong underlying development dimension emerges across countries, reflected in income, infrastructure, internet access, and life expectancy.
- Economic development alone does not explain all differences between countries. Investment, trade, inflation, unemployment, and education contribute additional dimensions of variation.
- Countries belonging to the same official income group can exhibit different socioeconomic profiles.
- Geographic proximity does not necessarily imply similar socioeconomic characteristics.
- Some countries lie between cluster profiles, highlighting that socioeconomic development is not always naturally divided into sharply separated categories.

## Limitations

- The analysis uses data from a single year (2022), so it does not capture changes in countries over time.
- Missing observations, particularly in education-related indicators, may affect the resulting patterns.
- Median imputation can conceal differences associated with missing data.
- Percentile capping reduces the influence of extreme observations but may also compress genuine differences between countries.
- Clustering results depend on preprocessing choices, feature selection, and algorithm assumptions.
- Cluster assignments should be interpreted as exploratory groupings rather than definitive classifications.

## Conclusion

This project demonstrates how unsupervised learning can reveal patterns in global socioeconomic data without relying on predefined country categories.

The analysis identifies a broad development dimension while also capturing distinct differences in macroeconomic conditions, investment, labour markets, trade, and education. By combining PCA with K-Means and hierarchical clustering, the project provides a multidimensional perspective on how countries compare and where their socioeconomic characteristics converge or diverge.

Ultimately, the results highlight that **understanding a country's development requires looking beyond a single economic indicator or classification.**
