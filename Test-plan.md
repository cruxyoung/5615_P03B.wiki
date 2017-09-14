# Test Plan  
To verify the usability and accessibility, a range of tests including unit test and acceptance test will be implemented. Currently the whole machine learning process is separated into several stages made up of loading data, displaying data, machine learning and finally displaying results. Ideally, influence function will be introduced to the project to interpret the model. In each iteration, we should make sure the framework can pass these tests:  
## Unit test
|Test Name|Description|Purpose|
| --- | --- | --- | 
|Load data|test the loading data part of framework|verify if the data in different format can be correctly loaded as numpy dataframe|
|Visualize data|test the visualization of input data|verify the figure can be correctly created by the visualization library|
|Order test|test how framework will react to the order|verify the framework can react correctly to the order input from user|
|Visualize result|test the visualization of output data|verify the framework can create figures according to the training result correctly|
|Generate influence function|test the generation of influence function|verify the influence function can be generate correctly|
|visualize influence function|test the visualization of influence function|verify figures of influence function can be generated correctly|