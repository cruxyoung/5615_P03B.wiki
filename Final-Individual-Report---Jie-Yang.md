### Unikey: jyan3010

# Contributions
## Technical contributions
| No.  | Task Name | Time | Link Evidence |
| --- | ---| --- | --- |
| 1 | research the source code | W6-W10 | https://github.com/cruxyoung/5615_P03B/tree/jie_influ/influence  |
| 2 | reduce the data set for debugging | W6-W8 | https://github.com/cruxyoung/5615_P03B/blob/jie_influ/scripts/data_transform.py |
| 3 | test the capacity our computing platform using different size of data | W6-W8 | https://github.com/cruxyoung/5615_P03B/tree/jie_influ/source_datasets | 
| 4 | build the final version of project  | W6-W12 | https://github.com/cruxyoung/5615_P03B/tree/master/source_datasets | 
| 5 | write the unit test for project | W8-W12 | https://github.com/cruxyoung/5615_P03B/blob/master/unittest/test.py |
### Description
#### Reduce the data size
We are given a latest paper about influence function and together the source code of it. To understand and use the theory and source code in our project, I spent lots of time to study the theory at the beginning. And then debugging the code also took me lots of time because the author obviously have a high performance computing platform so that he does not really need to care about the size of the data. But I only have laptop to do the same thing and after the original data being loaded, it needs roughly **27 GB** memory to temporarily storing the data during the computation. Unfortunately, our largest memory is only 16 GB which is far less than the requirement. So my solution is to divide the original data into ten parts, then only take one part for the training. By this way, I get the much smaller data and I can fit it into my small memory successfully. To verify the correctness of splitting in such a way, I compared each smaller result with the original data. And the pattern of these results have a similar pattern as the original one.
#### Build the final version of the project
During the development process, the project is composed of several python scripts so that it can be easily debugged. But this is not the format we want it to be when it is handed over to the client. So I reformat the code and directory so that our user can import the realised function to their scripts.
#### Tests
We do not have so many tests in this project because we only have a small number of functions which are exposed to customer. So that I only provide the tests for those functions rather than the process of computing influence.
#### Research the source code
The paper also comes with a source code which implemented the computation of influence value and the source code is under a MIT license which means we can use this code and modify it. The source code is constructed in a good structure and a docker file containing the environment is also provide, but there are not enough comments in the code so the adaption is still challenging. And the source code is design specifically for the experiments of the paper so many places are hard coded. I have to split the essential part out and reorganize them which is challenging as well.

## Non-technical contributions
| No.  | Task Name | Link Evidence |
| --- | ---| --- |
| 1 | write the document for clients | https://github.com/cruxyoung/5615_P03B/blob/master/README.md |
| 2 | record the video for demonstration | https://www.youtube.com/watch?v=RR16eqSK59M |
| 3 | communicate with the clients | N/A |
# Reflections
## Splitting the work 
In a group with 7 people, splitting work is not as simple as the small team which I am used to work in. The division should be finished at beginning and has a clear statement about the amount work of each person. Also in a project contains lots of research job, it is even harder to arrange the work because many advanced knowledge is based on the basic one. A person cannot skip basic one and do the advance directly. In other words, these researches are not parallel. So what we can do is arranging more meetings to teach each other and communicate about the learnt concepts with other group members constantly because everyone is learning in a different speed. This is how we keep up with other  members and make the work splitting possible.
## Project management
At the beginning, I tried to work on the project exactly as what XP said. But later I understand that we should consider the specialty of the project at the same time when we apply the XP. As mentioned several times before, our project is more like a research project, so basically we are trying to built a tool rather than using a tool to realize customers need directly. As a result, we barely have a specified user story and need to figure out the way of solution by ourselves. So those method for traditional web development or application development is not very suitable. 