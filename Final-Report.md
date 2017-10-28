# Design Structure
## Code Structure
The structure of the whole project is as shown below:<br/><br/>
your_prefer_package_name/<br/>
|-- README.md<br/>
|-- __init__.py<br/>
|-- Influ.py<br/>
|-- influence/<br/>
|&nbsp;&nbsp;&nbsp;&nbsp; |-- smooth_hinge.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- image_utils.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- hessians.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- genericNeuralNet.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- inception_v3.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- dataset.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- __init__.py<br/>
|-- unittest/<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- test.py<br/>
|-- scripts/<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- data_transform.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- rbf_test_fig.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- load_animals.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- rbf_test.py<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- __init__.py<br/>
|-- source_datasets/<br/>
|&nbsp;&nbsp;&nbsp;&nbsp;   |-- supermarket_600.csv<br/><br/>
The final design of the project is very different from the beginning. Initially, we were planning on making a command line tool for easing the process of machine learning. But after several times of meeting and working together with our client, we realize that what they actually need is to get a tool which contains the method from the source code. This tool should also enable them to generate influence function diagram based on their own data. So instead of making a command line tool, we make a package which can be imported into the script of our client. The repository of source code is here: https://github.com/kohpangwei/influence-release/      
## Composition
The project contains four directories:<br/>
1 influence function: Our project is based on the source code of the paper. All the basic functions and implemented training models are stored in here.<br/>
2 unittest: The directory for storing test code. The test.py contains unittest code for all functions provided by Influ.<br/>
3 source_datasets: This stores the data set for the test. Any dataset in format of csv, txt or xslx is suitable.<br/>
4 scripts: The scripts for data transforming, training and visualization. 'rbf_test.py' contains all the core function for training the model and computing the influence. 'rbf_test_fig' read the training output and generated the influence function diagram. This script will be triggered automatically after finishing the training, but user can all this again by calling Influ.visualization() and can send the scale parameter to get a better result of view. <br/>
## Influ
And Influ.py is the entrance of the package, client can import this class and use it to generate influence function diagram on their data. Loading data and converting data is implemented in the class itself, the class will also have an attribute dataset which contains the loaded data. Influ provides these four methods:
+ load_data(filename)<br/>
Load the data from your dataset, please be noticed that due to the design, the value of your label should be 1 and 2.
The format of dataset can be csv, txt or xlsx

+ convert(feature, label)
'feature' is a list of the features you choose. 'label' is your chosen label.This method will convert your dataset into a format that can be read by tensorflow and it will generate a compressed file called 'fake_data' which will be later read.

+ cal_influe(test_idx, gamma)
This will start training and compute influence function and display the plot for visualization automatically.
test_idx: This is the test data you choose as a standard to compute the euclidean distance for visualization.
gamma: This is the parameter for rbf kernel.

+ visualization(scale)
This will generate the plot again if you are not satisfied with the automatically generated plot. The reason for this is because the default scale for x axis and y axis is both 0.03. If you want to have better view on the distribution, you can set the scale by yoursef.    
# Technical Superiority
## tensorflow-gpu
In our project, we use tensorflow as the basic machine learning framework instead of scikit-learn, which is more complicated but the advantage is that tensorflow support not only CPU but also GPU. So with the help of CUDA platform and CNN kit from NVIDIA, the tensorflow could finish the training and influence function calculating in a much faster speed. 