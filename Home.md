## Welcome to the OOP-EX3 wiki!
<br />

![python icon](https://user-images.githubusercontent.com/68643157/147404598-99b5a950-be2c-4879-bf46-d88308df9558.png)

## This wiki includes five parts:
1. Home - Here you can read about the performance of this project compared to the other project 
2. Gnode - There you can read about the Node class
3. DiGraph - there you can read about the Digraph class
4. GraphAlgo - There you can read about the GraphAlgo class
5. How To Run - There you can read about how to run the project on your computer

## Performance Comparison
<br />

![perfromance](https://user-images.githubusercontent.com/68643157/147404612-67c5e53a-9d76-4f3e-a24e-2b86d8535ac4.png)

To examine our implementation in this project we had to run and compare our results with our other project done on java:

## The functions we have tested:
1. Shortest_path
2. CenterPoint.
3. TSP.

## Behind the testing process:
We loaded five different graphs in JSON format for the data directory and testes these three functions on all the graphs. 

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
|G1|load|-|0.0179|
|G2|load|-|0.0009|
|G3|load|-|0.0009|
|1000Nodes|load|-| 0.0399|
|10000Nodes|load|-|0.43583|
|G1|save|-|0.0009|
|G2|save|0.6|0.00199|
|G3|save|6|0.00299|
|1000Nodes|save|0.032|1.71736|
|10000Nodes|save|-|-|

## Data analysis:

In total, we can see that java is giving us better results than python.

## Testes on : 
* HP PROBOOK
* RAM Memory - 16.0 GB (15.8 GB usable)
* Processor - Intel(R) Core(TM) i7-10510U CPU @ 1.80GHz   2.30 GHz
