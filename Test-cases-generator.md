This part is implemented in [`test_cases_generator.py`](https://github.com/SuperElephant/Bisimulation_fyp_2019/blob/master/test_cases_generator.py). 

There are two ways to generate test cases.

The first method is called the brute-force generator. The main idea is to generate all possible digraphs with certain `node_number'  and 'edge_nmuber' (edges types) that are weakly connected. Then find their min 