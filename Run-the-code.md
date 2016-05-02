# Run "unfolder"

* This command unfold icosa-020.off: 
`../bin/unfolder -h s icosa-020.off` 
  * Then you will see a window pop up like this image: https://github.com/jmlien/unfolder/blob/master/imgs/ex01.png

  * You can press the space bar to visualize the unfolding motion.
https://github.com/jmlien/unfolder/blob/master/imgs/ex02.png

* To create svg file from the unfolding, you will need to turn off OpenGL rendering: `../bin/unfolder -g -h s icosa-020.off`
  * Then three svg files will be created, namely _icosa-020_s1462186363.svg_, _icosa-020_s1462186363_cut.svg_ and _icosa-020_s1462186363_tree.svg_. Your filenames will be slightly different.
  * Most modern web browser can open svg files or you can use [inkscape](https://inkscape.org/) to open these svg files.