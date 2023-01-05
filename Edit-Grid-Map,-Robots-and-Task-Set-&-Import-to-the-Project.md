## 1. Edit Grid Map & Robots

Edit csv files with Excel.

![image](https://user-images.githubusercontent.com/75373727/210769743-5217ab76-15a7-4c28-8e62-9e88a1ad9a34.png)

## 2. Convert (Grid Map & Robots) csv to json

The generated files will be put in `Assets/Convertor/json`, which is the correct location for the simulation program to read them.

![image](https://user-images.githubusercontent.com/75373727/210770070-0f494493-afc8-481b-a7af-091a23376dc3.png)

## 3. Generate task set

The generated files will be put in `Assets/Convertor/task_set`, which is the correct location for the simulation program to read them.

![image](https://user-images.githubusercontent.com/75373727/210770768-413e7ade-b25c-47ea-8ad9-9fe2cdfd8014.png)


## Remarks
* If you add new csv/json files, they will not be tracked by Git because there is `.gitignore` in `Assets/Convertor`
* Make sure there are no "holes" in the grid map because task generator will generate task in the holes, which is not reachable by the robots.
