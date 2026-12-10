## FAQ
1. 
	1. Q. What is a `.tsv` file?
	2. A. A `.tsv` is a tab-separated value file.
2. 
	1. Q. What does `unmlknum` stand for?
	2. A. `unmlknum` stands for UNM Lake Number.

## How Many Unique Lakes?

### Per File?

```python
import pathlib
import pandas as pd

dir_path = pathlib.Path("/Users/williamchuter-davies/Documents/Projects/P-8/WFSEL/data/mn_lakes")
tsv_paths = sorted(dir_path.glob("*.tsv"))

for tsv_path in tsv_paths:
	df = pd.read_csv(tsv_path, sep="\t")
	ser = df["unmlknum"]
	
	print(f"{tsv_path.stem}: {ser.nunique()}")
```

```
S2MSI1C_MN_2017_2m0iA4: 11730
S2MSI1C_MN_2017_2m0iCL: 11664
S2MSI1C_MN_2017_2m0iSD: 11722
S2MSI1C_MN_2018_2m0iA4: 11824
S2MSI1C_MN_2018_2m0iCL: 11773
S2MSI1C_MN_2018_2m0iSD: 11813
S2MSI1C_MN_2019_2m0iA4: 11846
S2MSI1C_MN_2019_2m0iCL: 11820
S2MSI1C_MN_2019_2m0iSD: 11841
S2MSI1C_MN_2020_2m0iA4: 11799
S2MSI1C_MN_2020_2m0iCL: 11773
S2MSI1C_MN_2020_2m0iSD: 11791
S2MSI1C_MN_2021_2m0iA4: 11754
S2MSI1C_MN_2021_2m0iCL: 11729
S2MSI1C_MN_2021_2m0iSD: 11748
S2MSI1C_MN_2022_2m0iA4: 11786
S2MSI1C_MN_2022_2m0iCL: 11749
S2MSI1C_MN_2022_2m0iSD: 11775
S2MSI1C_MN_2023_2m0iA4: 11723
S2MSI1C_MN_2023_2m0iCL: 11678
S2MSI1C_MN_2023_2m0iSD: 11714
S2MSI1C_MN_2024_2m0iA4: 11794
S2MSI1C_MN_2024_2m0iCL: 11767
S2MSI1C_MN_2024_2m0iSD: 11789
S2MSI1C_MN_2025_2m0iA4: 11749
S2MSI1C_MN_2025_2m0iCL: 11723
S2MSI1C_MN_2025_2m0iSD: 11743
```

### All Files?

```python
import pathlib
import pandas as pd
from functools import reduce

dir_path = pathlib.Path("/Users/williamchuter-davies/Documents/Projects/P-8/WFSEL/data/mn_lakes")
tsv_paths = sorted(dir_path.glob("*.tsv"))

l = []

for tsv_path in tsv_paths:
	df = pd.read_csv(tsv_path, sep="\t")
	ser = df["unmlknum"]
	
	l.append(ser)

s = reduce(lambda a, b: a[a.isin(b)], l)

print(f"Shared: {s.nunique()}")
```

```
Shared: 11369
```

## Inspecting Lake Data?

### .tsv Files
UMN_41008400_v1.0:
![[UMN_41008400_v1.0.png]]

> [!bug] Bug
> Observations are clustered near the start of each year because pandas is interpreting the date string `YYYYMMDD` as an integer.

> [!success] Solution
> Convert date string `YYYYMMDD` to datetime.

UMN_41008400_v1.1:
![[UMN_41008400_v1.1.png]]

Observation clustering is improved. However, UMN observation dates are not as frequent as ESA observation dates. Therefore, it is not possible to fit the UMN observation data into the ESA observation data pipeline. Some components, however, may be usable. 

UMN_41008400_v1.2:
![[UMN_41008400_v1.2.png]]

Stacking observations does not provide insight. No yearly trend was observed in any of the three variables.

### .shp Files

```sh
ogr2ogr -f "PostgreSQL" PG:"dbname=spatial" data/umn_lakes/product/MNWQ2010_new_ecoregion_wgs/MNWQ2010_new_ecoregion_wgs.shp -nln public.umn_lakes -lco SPATIAL_INDEX=GIST -nlt MULTIPOLYGON
```

UMN_Shapes_Source:
![[UMN_Shapes_Source.png]]

UMN_Shapes_PSQL
![[UMN_Shapes_PSQL.png]]

Source output and PSQL output provide identical map projections.

### Querying Metadata
Objective: To produce a count of distinct start days table and a HydroLAKES field values table for UMN Lakes.

The queries to produce these tables have already been written. They can be duplicated and fitted to `public.umn_lakes`.

> [!bug] Bug
> Tables are blank or null. An SRID or projection issue may have occurred.
> 
| unmlknum | 2011 | 2012 | 2013 | 2014 | 2015 | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 |
|:-------- |:---- |:---- |:---- |:---- |:---- |:---- |:---- |:---- |:---- |:---- |:---- |:---- |:---- |
| 01000100 | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| 01000200 | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| 01000300 | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| 01000400 | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| 01000500 | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| 01000600 | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
>
| umn_lakes_id | hylak_id | lake_name | country | continent | poly_src | lake_type | grand_id | lake_area_m2 | shore_len_m | shore_dev | vol_total_m3 | vol_res_m3 | vol_src | depth_avg_m | dis_avg_m3_per_s | res_time_days | elevation_m | slope_deg | wshd_area_m2 | pour_long_deg | pour_lat_deg |
|:------------ |:-------- |:--------- |:------- |:--------- |:-------- |:--------- |:-------- |:------------ |:----------- |:--------- |:------------ |:---------- |:------- |:----------- |:---------------- |:------------- |:----------- |:--------- |:------------ |:------------- |:------------ |
| 01000100     |          |           |         |           |          |           |          |              |             |           |              |            |         |             |                  |               |             |           |              |               |              |
| 01000200     |          |           |         |           |          |           |          |              |             |           |              |            |         |             |                  |               |             |           |              |               |              |
| 01000300     |          |           |         |           |          |           |          |              |             |           |              |            |         |             |                  |               |             |           |              |               |              |
| 01000400     |          |           |         |           |          |           |          |              |             |           |              |            |         |             |                  |               |             |           |              |               |              |
| 01000500     |          |           |         |           |          |           |          |              |             |           |              |            |         |             |                  |               |             |           |              |               |              |
| 01000600     |          |           |         |           |          |           |          |              |             |           |              |            |         |             |                  |               |             |           |              |               |              |

> [!success] Solution
> Transform `public.umn_lakes.wkb_geometry` SRID from `32615` to `4326` at transaction time.
>
| umn_lakes_id | 2011 | 2012 | 2013 | 2014 | 2015 | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 |
|:------------ |:---- |:---- |:---- |:---- |:---- |:---- |:---- |:---- |:---- |:---- |:---- |:---- |:---- |
| 01000100     | 4    | 23   | 14   | 16   | 23   | 5    | 16   | 25   | 17   | 14   | 57   | 21   | 85   |
| 01000200     | 5    | 22   | 14   | 16   | 24   | 5    | 18   | 26   | 17   | 14   | 57   | 21   | 84   |
| 01000300     | 5    | 22   | 13   | 17   | 24   | 6    | 19   | 27   | 17   | 14   | 58   | 19   | 84   |
| 01000400     | 5    | 22   | 13   | 17   | 24   | 6    | 19   | 27   | 17   | 14   | 58   | 19   | 85   |
| 01000500     | 6    | 21   | 13   | 16   | 24   | 7    | 18   | 27   | 17   | 14   | 57   | 19   | 84   |
| 01000600     | 6    | 19   | 13   | 16   | 24   | 7    | 18   | 26   | 17   | 13   | 57   | 19   | 84   |
>
| umn_lakes_id | hylak_id | lake_name | country                  | continent     | poly_src | lake_type | grand_id | lake_area_m2 | shore_len_m        | shore_dev | vol_total_m3 | vol_res_m3 | vol_src | depth_avg_m | dis_avg_m3_per_s | res_time_days | elevation_m | slope_deg | wshd_area_m2 | pour_long_deg | pour_lat_deg |
|:------------ |:-------- |:--------- |:------------------------ |:------------- |:-------- |:--------- |:-------- |:------------ |:------------------ |:--------- |:------------ |:---------- |:------- |:----------- |:---------------- |:------------- |:----------- |:--------- |:------------ |:------------- |:------------ |
| 01000100     | 107727   |           | United States of America | North America | SWBD     | 1         | 0        | 1340000      | 7070               | 1.72      | 6510000      | 0          | 3       | 4.8         | 0.368            | 204.8         | 329         | 2.86      | 40400000     | -93.064641    | 46.193753    |
| 01000200     |          |           |                          |               |          |           |          |              |                    |           |              |            |         |             |                  |               |             |           |              |               |              |
| 01000300     |          |           |                          |               |          |           |          |              |                    |           |              |            |         |             |                  |               |             |           |              |               |              |
| 01000400     | 1026013  |           | United States of America | North America | SWBD     | 1         | 0        | 150000       | 2029.9999999999998 | 1.48      | 260000       | 0          | 3       | 1.8         | 0.066            | 46.4          | 392         | 0.66      | 6200000      | -93.142158    | 46.548936    |
| 01000500     | 1025420  |           | United States of America | North America | SWBD     | 1         | 0        | 300000       | 2660               | 1.37      | 810000       | 0          | 3       | 2.7         | 0.101            | 92.4          | 385         | 1.28      | 9400000      | -93.141939    | 46.595509    |
| 01000600     |          |           |                          |               |          |           |          |              |                    |           |              |            |         |             |                  |               |             |           |              |               |              |

> [!warning]
> 5444 of the 12194 (44.64%) of lakes could not be linked to HydroLAKES.

### Querying NOAA HMS
An identical strategy can be used to compute the smoke season of a given lake. However, there are not enough observations during the smoke season of any given lake to observe a trend in any of the three variables. 2024 and 2025 HOAA HMS, however, should be extracted, transformed, and loaded into PostgreSQL.

## Gathering Results

### Methods
Since UMN Lakes observations are temporally sparse, fitting these data into the ESA Lakes pipeline will not be possible due to the ESA Lakes pipeline's reliance on observation density $\rightarrow$ the methodology must be agnostic to temporally sparse data $\rightarrow$ the methodology must be centred around event response.

#### Naive Deltas

##### Overview
1. Order observations by date
2. Group observations by lake and year
3. For each lake-year group, iterate over all observations to compute:

1.$$\delta_i = v50\%_i - v50\%_{i - 1}$$

Where $\delta_i$ is a naive delta, $v50\%_i$ is the median value of the second observation in the pair, and $v50\%_{i - 1}$ is the median value of the first observation in the pair.

2.$$N = |\mathbb{E}|$$

Where $N$ is the number of elements in the set of events between the first observation in the pair and the second observation in the pair, $\mathbb{E}$.

3.$$x_k = \frac{ \mathbb{e}_k - j_{i - 1}}{j_i - j_{i - 1}}$$

Where $x_k$ is the normalised position of some event $e_k \in \mathbb{E}$, $j_{i - 1}$ is the absolute position of the first observation in the pair, and $j_i$ is the absolute position of the second observation in the pair.

3.$$\mu = \frac{1}{N} \sum_{k = 1}^N{x_k}$$

Where $\mu$ is the population mean.

4.$$\sigma = \sqrt{ \frac{1}{N} \sum_{k = 1}^N{(x_k - \mu)^2} }$$

Where $\sigma$ is the population standard deviation.

5.$$g_1 = \frac{ \sum_{k = 1}^N{(x_k - \mu)^3} }{N \sigma^3}$$

Where $g_1$ is the Fisher-Pearson coefficient of skewness.

##### Results

UMN_naive_deltas_v1.0:
![[UMN_naive_deltas_v1.0.png]]

No apparent correlation between number of events between observations (N) and the change in observation metric (Delta), which is expected of naive deltas. Seasonality needs to be accounted for. This can be accomplished by performing a per-lake Harmonic ANalysis of Time Series (HANTS)/Fourier Analysis. 

#### HANTS (Iteration 1)
HANTS is a procedure that can be used to model a periodic time dependent data set by decomposing the set into a sum of sinusoidal functions:
$$S_N(x) = a_0 + \sum_{n = 1}^{N}{ \left( a_n \cos{ \left( 2 \pi \frac{n}{P} x \right) } + b_n \sin{ \left( 2 \pi \frac{n}{P} x \right) } \right) }$$

##### Overview
The vector $\vec{a} = \begin{bmatrix} a_0, a_1, \dots a_n \end{bmatrix}$ can be computed by minimising the sum of squares of differences for the system $\matrix{X} \vec{a} = \vec{y}$, such that

$$\begin{align}
\matrix{X} &= \begin{bmatrix} 
1 & \cos{ \left( \frac{2 \pi}{365} j_1 \right) } & \sin{ \left( \frac{2 \pi}{365} j_1 \right) } & \cos{ \left( \frac{4 \pi}{365} j_1 \right) } & \sin{ \left( \frac{4 \pi}{365} j_1 \right) } \\
1 & \cos{ \left( \frac{2 \pi}{365} j_2 \right) } & \sin{ \left( \frac{2 \pi}{365} j_2 \right) } & \cos{ \left( \frac{4 \pi}{365} j_2 \right) } & \sin{ \left( \frac{4 \pi}{365} j_2 \right) } \\
\vdots & \vdots & \vdots & \vdots & \vdots \\
1 & \cos{ \left( \frac{2 \pi}{365} j_i \right) } & \sin{ \left( \frac{2 \pi}{365} j_i \right) } & \cos{ \left( \frac{4 \pi}{365} j_i \right) } & \sin{ \left( \frac{4 \pi}{365} j_i \right) }
\end{bmatrix} \\\\
\vec{y} &= \begin{bmatrix} v50\%_1 \\ v50\%_2 \\ \vdots \\ v50\%_i \end{bmatrix}
\end{align}$$

where $j$ is the *d.o.y.* (day of year) of some observation $i$.

The HANTS procedure implements iterative outlier rejection to optimise $\vec{a}$ (iteration is performed until either $\vec{a}$ is optimised or until the iteration limit is reached). At each iteration step, $\vec{a}$ is computed from the set of inlier observations and a standard deviation $\sigma$ is computed from the set of inlier residuals. Residuals whose magnitude exceed $3 \sigma$ are re-classified as outliers. The purpose of iterative outlier rejection is to limit the influence of abnormal observations from the shape of the model.

##### Results

UMN_HANTS_iterations:
![[UMN_HANTS_iterations.png]]

v1: harmonics + indicators $\rightarrow$ v2: harmonics: the removal of indicator variables from the design matrix $\matrix{X}$ has little impact on the model. Therefore, indicator variables shall be removed from consecutive iterations to improve simplicity. The removal of the indicator variables improves the inclusivity rate by ~3% and the plausibility rate by ~0.5%.

v2: harmonics $\rightarrow$ v2: harmonics + log: applying a log factor to each of the three variables has no impact on the inclusivity rate. However, applying a log factor to CL design matrices improves the plausibility rate by ~7%. However, applying a log factor to the A4 and SD design matrices is detrimental. Therefore, linear scaling shall be applied to the A4 and SD design matrices for consecutive iterations.

UMN_HANTS_a_0_v_sigma:
![[UMN_HANTS_a_0_v_sigma.png]]

UMN_HANTS_diagnostic_a4:
![[UMN_HANTS_diagnostic_a4.png]]

N/A

UMN_HANTS_diagnostic_cl:
![[UMN_HANTS_diagnostic_cl.png]]

CL patterns still appear to be U-shaped for select lakes, unsure why. Current implementation stacks yearly data for improved remote sensing coverage. However, certain models are inaccurate. Limiting observations to low-smoke years may improve model accuracy.

UMN_HANTS_diagnostic_sd:
![[UMN_HANTS_diagnostic_sd.png]]

N/A

UMN_HANTS_N_v_R:
![[UMN_HANTS_N_v_R.png]]

No apparent correlation between number of events between observations (N) and the change in observation metric (Delta).

#### HANTS (Iteration 2)
Of the available methodologies, HANTS appears to be the most promising. However, the previous iteration was limited by its ability to apply the procedure across more than one grouping strategy. Therefore, a system of representing and solving the system, $\mathbf{y} = \matrix{X} \mathbf{ \beta }$, for dynamic grouping needs to be developed.

##### Overview
Dynamic grouping can be achieved by implementing a framework under which a groupby key can be swapped in/out:

```mermaid
flowchart LR
    S[Product DataFrame] --> |"pd.groupby(KEY)"| G_1[Group 1] & G_2[Group 2] & G_3[...] & G_4[Group N]
    G_1 --> |"build_X()<br>build_y()<br>HANTS()"| M_1[Model 1]
    G_2 --> |"build_X()<br>build_y()<br>HANTS()"| M_2[Model 2]
    G_3 --> |"build_X()<br>build_y()<br>HANTS()"| M_3[...]
    G_4 --> |"build_X()<br>build_y()<br>HANTS()"| M_4[Model N]
    M_1 & M_2 & M_3 & M_4 --> E[Models DataFrame]
```

`build_X`, `build_y`, and `HANTS` remain constant irrespective to the groupby key.

##### Development
**Objective 1**: Write  `compute_umn_lakes_models.py`.

The purpose of `compute_umn_lakes_models.py` is to apply `HANTS` for each logical group within `product_dataframe` for a given groupby key.

 - [x] **Step 1**: Write `build_parser`
 - [x] **Steo 2**: Write `arguments_are_valid`
 - [x] **Steo 3**: Write `main`
 - [x] **Steo 4**: Write `build_umn_lakes_models_dataframe`
 - [x] **Steo 5**: Write `build_umn_lakes_models_row`
 - [x] **Steo 6**: Write `compute_umn_lakes_model`
 - [x] **Steo 7**: Write `build_X`
 - [x] **Steo 8**: Write `build_y`
 - [x] **Steo 9**: Write `build_fourier_basis`
 - [x] **Steo 10**: Write `HANTS`
- [ ] 

**Objective 2**: Swap Out the default Field/ID/Year groupby Key for Field/ID/Smoke groupby Key

- [ ] **Step 1** Categorise each observation as occurring in either a high smoke year ("HI") or a low smoke year ("LO")