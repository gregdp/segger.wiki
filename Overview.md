[< Home](https://github.com/gregdp/segger/wiki/)

* Segger is a plugin for [UCSF Chimera](https://www.cgl.ucsf.edu/chimera/).
* The main UI for Segger is the **Segment Map** dialog which can be launched from Tools - Volume Data.
* The segmentation approach is based on the [wathershed method](https://en.wikipedia.org/wiki/Watershed_(image_processing)), a non-parametric clustering technique related to [mean-shift clustering](https://en.wikipedia.org/wiki/Mean_shift). Unlike parametric techniques (e.g. k-means clustering), the number of clusters does not need to be known at the start. Also, the resulting regions are not dependent on any input other than the density map itself.
* While this method produces many small regions in noisy and high-resolution maps, this is overcome by grouping of regions using [scale-space filtering](https://en.wikipedia.org/wiki/Scale_space).
* Grouping information is stored hierarchically, so grouped regions can be interactively ungrouped and regrouped to adjust the results.
* The **Fit to Segments** dialog (also under Tools - Volume Data) allows the use of segmentations to rigidly dock atomic structures into a density map, and can also show docking statistics such as Z-score for determining confidence of fit.
* Segger was conceived and developed by Greg Pintilie, along with Ph.D. advisors at [MIT](http://web.mit.edu/), [Dave Gossard](http://meche.mit.edu/people/faculty/GOSSARD@MIT.EDU), [Jon King](https://biology.mit.edu/people/jonathan_king), and also [Wah Chiu](https://profiles.stanford.edu/wah-chiu) and his group. It was released as Chimera plugin with help from Tom Goddard on the UCSF chimera team. See the publications below for more details.

[< Home](https://github.com/gregdp/segger/wiki/)

