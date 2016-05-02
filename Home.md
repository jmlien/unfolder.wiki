Welcome to the unfolder wiki!

We will use **cmake** to build the project.
* Read this if you have no idea what cmake is: https://cmake.org/runningcmake/

**To compile the code on Unix/Linux/OSX**

1. Go to "unfolder" and then tyep "cmake CMakeLists.txt"

**To compile the code on Windows**

1. use cmake_gui and provide the location of your folder as the following. Use your local path to the "unfolder" directory.
https://github.com/jmlien/unfolder/blob/master/imgs/step-01.png

2. Click "Configure". It will give a warning saying that "build" directory does not exist. Go ahead and create the directory. Then, you will see some errors. We will fix these errors next. (Let me know if you know how to avoid this step)
https://github.com/jmlien/unfolder/blob/master/imgs/step-02.png

3. Provide the location of glut and then click "Configure" again. 
https://github.com/jmlien/unfolder/blob/master/imgs/step-03.png

4. Then click "Generate"; you will see some warnings but that is OK too.
https://github.com/jmlien/unfolder/blob/master/imgs/step-04.png

5. Go to "build" directory, and then open "ALL_BUILD.vcxproj". Make the "unfolder" as the startup project.
https://github.com/jmlien/unfolder/blob/master/imgs/step-05.png

6. Open Property page. Change output directory from "C:\your_local_path\unfolder\build\Debug\" to "C:\your_local_path\unfolder\bin\"
https://github.com/jmlien/unfolder/blob/master/imgs/step-06.png

7. Compile. You should be able to find unfolder.exe in the "bin" directory. 