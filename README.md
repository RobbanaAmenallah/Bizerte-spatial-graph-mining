# Bizerte Spatial Graph Mining

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![QGIS](https://img.shields.io/badge/QGIS-qgis2web-589632?logo=qgis&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-Web%20Map-199900?logo=leaflet&logoColor=white)

Applied spatial graph mining on the road network and urban zones of the Bizerte governorate (Tunisia), from raw shapefiles to an interactive web map.

## Live Interactive Map

**[Open the interactive map](https://robbanaamenallah.github.io/Bizerte-spatial-graph-mining/qgis2web_2026_12_09-03_41_10_359190/)**

`https://robbanaamenallah.github.io/Bizerte-spatial-graph-mining/qgis2web_2026_12_09-03_41_10_359190/`

**Executed notebook:** [BizerteGraphMining.ipynb](BizerteGraphMining.ipynb)

## Project Overview

This project turns three official geographic layers of Bizerte into graphs and uses graph mining methods to study how well urban zones are connected by roads. It covers:

- **Spatial graph mining** on a real road network, with road length as the travel cost.
- **Road network analysis**: junctions, components, centrality and communities.
- **Urban accessibility**: distance from each urban zone to the road, and road trips between zones.
- **Network connectivity**: which zones are on the main road network and which are not.
- **Road vulnerability**: bridges, articulation points and simulated road failures.
- **Hypothetical shortcuts**: zone pairs that are close in a straight line but far by road.
- **Delegation comparison**: access, connectivity, hub distance and vulnerability for the 14 delegations.
- **Graph Neural Networks**: a fair comparison of an MLP and a GCN on held-out delegations.

## Project Objectives

1. Build a weighted road graph from mapped road lines and attach every urban zone to its nearest road line.
2. Identify central junctions, road communities and possible gaps in the network.
3. Test whether simple graph scores can predict links between nearby urban zones.
4. Measure how the network reacts when one road section or one junction fails.
5. Check whether message passing (GCN) helps predict travel distance for unseen delegations.
6. Compare delegations and publish the results as an interactive web map.

## Dataset

The data are three shapefiles (SHP + SHX + DBF) in the `Bizerte_3_Shapes_UTM32N_sources/` folder, also provided as a ZIP file. The source field `ADM_GOV` is `BIZERTE`.

| Layer | File | Features | Content |
|---|---|---|---|
| Administrative boundaries | `ADM_BZ32` | 16 polygons | 14 named delegations, 1 extra small Bizerte Nord polygon and 1 special area `LACS` (Lake Bizerte, `ADM_COD = 0`) |
| Road network | `RTE_BZ32` | 10,649 records | 10,647 lines and 2 points |
| Urban zones | `ZU_BZ32` | 291 polygons | Urban areas; one of them lies inside LACS |

**Projections**

- **EPSG:32632 (WGS 84 / UTM zone 32N)** for all spatial analysis, because distances are in metres. The files have no `.prj`, so this CRS is assigned after checking that the coordinates fall in Bizerte (9.08–10.28 °E, 36.72–37.34 °N).
- **EPSG:4326 (WGS 84)** for the GeoJSON files used by the web map.

## Methodology

The notebook follows the eight sections of the assignment. The original questions and point values are kept, and each question has a short answer based on the measured values.

| Section | Title in the notebook | What it does |
|---|---|---|
| **Setup** | Upload and CRS | Loads the three layers, assigns EPSG:32632 and counts the features. |
| **S1** | Build the actual road network | Splits roads at mapped crossings, builds a length-weighted graph and attaches each urban zone to the nearest road **line**. |
| **S2** | Road centrality and communities | Ranks junctions by weighted betweenness and finds Louvain communities without using length as tie strength. |
| **S3** | Test link scores; identify hypothetical shortcuts | Links zones within a 6 km road trip, tests Common Neighbours, Jaccard and Adamic–Adar on hidden links, and lists long detours. |
| **S4** | Urban motifs and structural anomalies | Counts triangles and compares them with 25 degree-preserving random graphs. |
| **S5** | Random walks and simple node vectors | Runs a short random walk and counts same- and cross-delegation neighbours (not trained embeddings). |
| **S6** | Actual road-segment failures | Finds bridges and articulation points, removes one road section and counts the newly separated zone pairs. |
| **S7** | Message passing and a fairer GCN comparison | Computes one- and two-hop averages, then compares an MLP and a GCN on three held-out delegations. |
| **S8** | Compare delegations; typed graph | Builds a graph with typed links (road, access, membership) and compares the 14 delegations. |
| **Export** | QGIS + qgis2web | Exports 7 layers to a GeoPackage (EPSG:32632) and to GeoJSON (EPSG:4326) for QGIS. |

## Key Results

All values come from the saved outputs of the executed notebook.

| Topic | Result |
|---|---|
| Road sections after splitting at crossings | 13,059 (from 10,649 source records) |
| Road graph | 11,714 nodes, 13,210 edges, 244 connected components |
| Main road component | 10,870 nodes (92.8 %) and 273 of the 291 urban zones |
| Median distance from a zone to its road | 60.5 m |
| Most central junctions | All five on one corridor in Mateur (betweenness 0.239–0.282) |
| Road communities | 79 (modularity 0.967) |
| Urban graph (road trip ≤ 6 km) | 291 zones, 604 links |
| Link prediction (AUC, 20 hidden links) | Common Neighbours 0.953, Jaccard 0.949, Adamic–Adar 0.958, straight-line baseline 0.515 |
| Long detours (straight line ≤ 10 km, ratio ≥ 1.5) | 1,331 zone pairs; the 10 largest are kept as **unverified** shortcut hypotheses |
| Triangles and transitivity | 776 and 0.713, against 25.6 ± 3.8 and 0.023 in random graphs |
| Road bridges / junction articulation points | 5,209 / 3,145 |
| Worst single road failure | Removing a 374 m section (road 247) creates 1,076 new disconnected zone pairs; zones 67, 69, 70 and 71 in Sedjnane are cut off |
| Worst junction failure | S(1) falls from 0.9279 to 0.9206 (Djoumine); no urban zone is cut off |
| Travel distance to the hub, held-out delegations (MAE) | Baseline 18.2 km, MLP 20.7 ± 0.7 km, GCN 16.4 ± 1.7 km (5 seeds) |
| Longest median hub trips | Ras El Djebel 52.5 km, Bizerte Nord 52.4 km, Ghar El Meleh 49.7 km |

**How to read these results**

- Distances are road distances in the mapped network (metres or kilometres), not measured travel times.
- The link prediction test uses only 40 pairs (20 hidden links and 20 negatives), so the AUC values are approximate.
- The GCN beats the MLP in all 5 seeds, but it is only about 2 km better than the simple baseline. This single test does not show that a GCN always wins.
- Shortcut hypotheses are analytical suggestions. They are **not** existing roads or proposed projects.
- Betweenness and communities use sampling and random seeds; with other library versions the values may change slightly.

## Interactive Web Map

The website was generated directly with **QGIS**, the **qgis2web** plugin and **Leaflet**, from the layers exported by the notebook. It is published without any change, in its original folder `qgis2web_2026_12_09-03_41_10_359190/`.

**Layers**

| Layer | Content |
|---|---|
| Key Junctions | The five most central junctions and the worst junction failure |
| Simulated Road Failure | The road section removed in S6 |
| Critical Roads | Bridges whose removal separates at least one pair of urban zones |
| Hypothetical Shortcuts | The 10 largest detours, drawn as dashed unverified lines |
| Urban Access Links | Straight link from each urban zone to its nearest road |
| Road Network | All road sections |
| Urban Zones | The 291 urban zones with their indicators |
| LACS – Special Area | Lake Bizerte, shown apart because it is not a delegation |
| Road Accessibility | Delegations by median distance to the road |
| Travel Distance to Hub | Delegations by median road trip to the Mateur hub |
| Network Connectivity | Delegations by share of zones on the main road network |

**Features**

- Interactive layer control (layer tree).
- Zoom and navigation.
- Clickable popups with the attributes of each feature.
- Delegation search (by delegation name).
- Distance measurement tool.
- Thematic legends.

The map has no base map: it only shows the project layers, so it works without any external tile service.

## Technologies Used

- **Python** and **Jupyter Notebook**
- **GeoPandas** (with Shapely and pyogrio) for spatial data
- **NetworkX** for graphs
- **NumPy**, **Pandas** and **SciPy** for computation
- **Scikit-learn** for evaluation (AUC)
- **PyTorch** (CPU) for the MLP and the GCN
- **Matplotlib** for the preview map
- **QGIS**, **qgis2web** and **Leaflet** for the interactive map
- **GitHub Pages** for hosting

## Project Structure

```
Bizerte-spatial-graph-mining/
├── BizerteGraphMining.ipynb              # Final executed notebook (S1–S8, answers and outputs)
├── BizerteGuide.ipynb                    # Short guide provided with the assignment
├── Bizerte_3_Shapes_UTM32N_sources/      # Original dataset (ADM, RTE and ZU shapefiles + README)
├── Bizerte_3_Shapes_UTM32N_sources.zip   # Same dataset as one ZIP (for upload in the notebook)
├── bizerte_outputs/                      # Results exported by the notebook
│   ├── bizerte_graph_mining_utm32n.gpkg  # 7 layers in EPSG:32632
│   └── *_wgs84.geojson                   # The same 7 layers in EPSG:4326
├── Version_QGIS.qgz                      # QGIS project used to style the map
├── qgis2web_2026_12_09-03_41_10_359190/  # Original website generated by qgis2web
│   ├── index.html                        # Entry page of the interactive map
│   ├── css/ js/ webfonts/ images/        # Leaflet and plugin files
│   ├── data/                             # Layer data used by the map
│   ├── legend/                           # Legend images
│   └── layers/ custom_code/              # Other qgis2web files
├── .nojekyll                             # Lets GitHub Pages serve the files as they are
├── .gitignore
└── README.md
```

## How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/RobbanaAmenallah/Bizerte-spatial-graph-mining.git
   cd Bizerte-spatial-graph-mining
   ```
2. **Open the notebook** `BizerteGraphMining.ipynb` in Jupyter (or Google Colab).
3. **Install the dependencies.** The first code cell installs any missing package. You can also install them yourself:
   ```bash
   pip install geopandas shapely pyogrio networkx scipy scikit-learn torch matplotlib
   ```
4. **Run all cells.** Run locally from the repository folder, the notebook finds the dataset by itself. In Colab, upload `Bizerte_3_Shapes_UTM32N_sources.zip` when the first cell asks for it. The results are written to `bizerte_outputs/`.
5. **Open the QGIS project** `Version_QGIS.qgz` in QGIS. It reads the layers from `bizerte_outputs/` with relative paths.
6. **Open the interactive map**: use the live link above, or open `qgis2web_2026_12_09-03_41_10_359190/index.html` in a web browser.

The notebook was executed locally (Python 3.12). The Colab steps are supported by the notebook code but were not tested in Colab.

## Limitations

- The road graph depends on the quality of the mapped road data: 244 components and 18 urban zones outside the main network may partly be digitizing gaps (for 8 of these zones, a main road is less than 150 m away).
- Every mapped crossing becomes a junction, but some crossings may be bridges or overpasses that cannot be used to turn.
- Access links are straight lines from each zone to its nearest road, not surveyed access roads.
- Hypothetical shortcuts are analytical suggestions, not validated infrastructure projects.
- Graph centrality describes shortest paths in the mapped network; it is not the same as observed traffic.
- The dataset has no `.prj` file; EPSG:32632 was assigned after checking the coordinates and should be confirmed with the data source.

## Academic Context

- Academic project — Master 2
- Applied Spatial Graph Mining
- December 2026
