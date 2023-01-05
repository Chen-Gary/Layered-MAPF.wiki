## 1. How to choose different Config files?

Follow the figure below to set the config file.
Some config files are available under `Assets/Config`.

![image](https://user-images.githubusercontent.com/75373727/210759727-2b94a282-f2e1-4f4e-87de-29428b4bc648.png)

## 2. Add new or modify the config files?

To add the new config file:

![image](https://user-images.githubusercontent.com/75373727/210760932-c2e003a4-cd88-4cbb-8927-5842ff2e1e57.png)

Please refer to the provided config files to set the values. Some fields are illustrated as follows:
* `_comment`: Completely useless. You can write whatever you want in it. I use it to record some simulation results or some remarks.
* `_needGraphics`: You are recommended to set it to true. Otherwise, you will feel like the program is "stuck" when the simulation starts because the computation of the whole simulation will be executed in one frame. The program will be "stuck" forever if there is a deadlock, and you will not know about it.
* `_delayBetweenPasses`: You can change this field even when the simulation is running so that you can debug easier.
* `_renderMode`: You can change this field even when the simulation is running. But sometimes such action will crash the program.
* `_mapJsonFileName` / `_robotJsonFileName` / `_taskSetJsonFileName`: The JSON files should be put in this path.
  ```c#
  // filename = _taskSetJsonFileName
  string path = Path.Combine(Application.dataPath, "Convertor", "task_set", filename + ".json");
  ```
  > [Application.dataPath](https://docs.unity3d.com/ScriptReference/Application-dataPath.html)

![image](https://user-images.githubusercontent.com/75373727/210761571-2c5cff69-bcc9-4732-a7ba-0e2ec9fe4c41.png)


## 3. Remarks

At this point, you will have to adjust the camera manually if the grid map dimension changes...

![image](https://user-images.githubusercontent.com/75373727/210766872-d6def7a8-dab1-45b9-9f6c-29bd8d8ef56f.png)

Some important parameters are marked in red boxes: 

![image](https://user-images.githubusercontent.com/75373727/210766927-25cf4f13-6c42-4f0b-9ae3-d9731b9b9bae.png)
