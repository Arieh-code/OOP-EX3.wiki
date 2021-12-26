## Welcome to the OOP-EX3 wiki!
<br />
![python logo](https://library.kissclipart.com/20180927/xvw/kissclipart-python-language-clipart-logo-python-brand-36a28c16ef6d7dcd.jpg)

## This wiki includes five parts:
1. Home - Here you can read about the performance of this project compared to the other project 
2. Gnode - There you can read about the Node class
3. Edge - There you can read about the Edge class  
4. DiGraph - there you can read about the Digraph class
5. GraphAlgo - There you can read about the GraphAlgo class
6. How To Run - There you can read about how to run the project on your computer

## Performance Comparison
<br />
![perfromance](https://cdn-icons-png.flaticon.com/512/939/939354.png)

To examine our implementation in this project we had to run and compare our results with our other project done on java:

## The functions we have tested:
1. Shortest_path
2. CenterPoint.
3. TSP.

## Behind the testing process:
We loaded six different graphs in Json format for the data directory and testes these three functions on all the graphs. 

## Results Table: 

|Graph|Algorithm |Java |Python|
|------|------|---------|------|
|G1|Center point|0.00122|0.10076|
|G2|Center point|0.0018|0.75458|
|G3|Center point|0.00322|4.58018|
|1000Nodes|Center point|2.4915| -|
|10000Nodes|Center point|1195.06|-|
|G1|ShortestPath|0.032|0.05|
|G2|ShortestPath|0.032|0.07|
|G3|ShortestPath|0.032|0.09|
|1000Nodes|ShortestPath|0.032| -|
|10000Nodes|ShortestPath|-|-|
|G1|TSP|0.067|0.00805|
|G2|TSP|0.6|0.005|
|G3|TSP|6|0.02|
|1000Nodes|TSP|0.032| -|
|10000Nodes|TSP|-|-|

## Data analysis:

In total we can see that java is giving us better results over python.

## Testes on : 
* HP PROBOOK
* RAM Memory - 16.0 GB (15.8 GB usable)
* Processor - Intel(R) Core(TM) i7-10510U CPU @ 1.80GHz   2.30 GHz
