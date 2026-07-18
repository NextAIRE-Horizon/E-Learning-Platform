# GNN workshop notebooks

Graph Neural Networks for Applied Research: a one-day, hands-on workshop.

| Notebook | Topic | Lab time | Training time (CPU) |
|---|---|---|---|
| 01_graphs_as_data | Stations table to graph, PyG `Data`, sanity checks | 45 min | none |
| 02_message_passing | Message passing by hand, own layer vs PyG, first trained GNN | 50 min | seconds |
| 03_virtual_sensors | Spatial estimation with masked training, IDW baseline | 70 min | about 2 min |
| 04_forecasting | 3 h ahead forecasting, graph design from wind physics | 70 min | about 1 min |
| 05_your_own_data | Template: CSV to trained model, missing data, checklist | 40 min | under 1 min |

- Student versions are in this folder; exercise cells contain `TODO`s and are never needed by later cells.
- `solutions/` holds the same notebooks with exercises solved and all outputs stored.
- Data is simulated inside each notebook (200 stations, 60 days, hourly). No downloads.

## Setup

Google Colab: upload a notebook and run the first cell.

Local:

    pip install -r requirements.txt
    jupyter lab

Tested with Python 3.13, torch 2.15.0 (CPU), torch_geometric 2.8.1.
