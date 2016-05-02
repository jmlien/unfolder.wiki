# Run "unfolder"

### Go to "unfolder/models" directory and try the following commands

* Try the command without any arguments: `../bin/unfolder`. This will give you a list of command line arguments.
* This command unfold icosa-020.off: 
`../bin/unfolder -h s icosa-020.off` 
  * Then you will see a window pop up like this image: https://github.com/jmlien/unfolder/blob/master/imgs/ex01.png

  * You can press the space bar to visualize the unfolding motion.
https://github.com/jmlien/unfolder/blob/master/imgs/ex02.png
  * You can also press "?" then the program will print a list of GUI options to the console. 

* To **create svg file** from the unfolding, you will need to turn off OpenGL rendering: `../bin/unfolder -g -h s icosa-020.off`
  * Then three svg files will be created, namely _icosa-020_s1462186363.svg_, _icosa-020_s1462186363_cut.svg_ and _icosa-020_s1462186363_tree.svg_. Your filenames will be slightly different.
  * Most modern web browser can open svg files or you can use [inkscape](https://inkscape.org/) to open these svg files.

* To unfold a **non-convex** model, it usually requires many attempts. In this case, use "-r" flag like: `../bin/unfolder -h s -r 100 Heart_Pendant.obj`. This tells the program to use the "steepest edge" heuristic method and attempt at most 100 times until the mesh is unfolded without overlapping.

* **To test your implementation**, you will need to tell the program to use your code by giving: `../bin/unfolder -h 1 icosa-020.off`  or `../bin/unfolder -h 2 icosa-020.off`. 