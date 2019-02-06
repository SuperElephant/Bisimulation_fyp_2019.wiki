[`visualization.py`](https://github.com/SuperElephant/Bisimulation_fyp_2019/blob/master/visualization.py) is used to visualize `networkx.MultiDiGraph` with or without a certain partition.

![test](https://user-images.githubusercontent.com/18574971/52313382-314dc100-29a6-11e9-861e-1d755bd3d7fb.png)
![inlist](https://user-images.githubusercontent.com/18574971/52313385-3579de80-29a6-11e9-8c57-ae746b36194b.png)

# Funcations
- `plot_graph(graph, file_name='test')`
- `plot_graph_with_partition(graph, blocks=None, file_name='test')`

---
**Note** the experiment [#1](https://github.com/SuperElephant/Bisimulation_fyp_2019/issues/1) is done under [`881a6d7d22`](https://github.com/SuperElephant/Bisimulation_fyp_2019/tree/881a6d7d226d444b1a1b7f80c7b006e705d72432). And since commit [`d099184`](https://github.com/SuperElephant/Bisimulation_fyp_2019/commit/d09918403d6487133cbb782c319d82c12580d38e) the methods have been changed (the visualization will be slightly different). However, the main function tested remains unchanged.