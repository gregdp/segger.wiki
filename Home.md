Welcome to the segger wiki!

Segger is a tool for segmenting 3D density maps obtained using cryo-electron microscopy (CryoEM). It is a plugin for [UCSF Chimera](https://www.cgl.ucsf.edu/chimera/).

* The main UI for Segger is the **Segment Map** dialog which can be launched from Tools - Volume Data.
* The segmentation approach is based on the [wathershed method](https://en.wikipedia.org/wiki/Watershed_(image_processing)), a non-parametric clustering technique related to [mean-shift clustering](https://en.wikipedia.org/wiki/Mean_shift). Unlike parametric techniques (e.g. k-means clustering), the number of clusters does not need to be known at the start. Also, the resulting regions are not dependent on any input other than the density map itself.
* While this method produces many small regions in noisy and high-resolution maps, this is overcome by grouping of regions using [scale-space filtering](https://en.wikipedia.org/wiki/Scale_space).
* Grouping information is stored hierarchically, so grouped regions can be interactively ungrouped and regrouped to adjust the results.
* The **Fit to Segments** dialog (also under Tools - Volume Data) allows the use of segmentations to rigidly dock atomic structures into a density map, and can also show docking statistics such as Z-score for determining confidence of fit.
* Segger was conceived and developed by Greg Pintilie, along with Ph.D. advisors at [MIT](http://web.mit.edu/), [Dave Gossard](http://meche.mit.edu/people/faculty/GOSSARD@MIT.EDU), [Jon King](https://biology.mit.edu/people/jonathan_king), and also [Wah Chiu](https://profiles.stanford.edu/wah-chiu) and his group. It was released as Chimera plugin with help from Tom Goddard on the UCSF chimera team. See the publications below for more details.

Highlights:

* November 2017 - Paper in Nature uses Segger to segment proteins and RNA in a [DNA-binding transcription complex](https://www.nature.com/articles/nature24658).
* April 2017 - Paper in Elife on [AAA+ unfoldase](https://www.ncbi.nlm.nih.gov/pubmed/28390173) cites Segger. [Cryo-EM](http://people.csail.mit.edu/gdp/cryoem.html) is shedding light on amazing molecular mechanisms.
* May 2017 - Paper in Science uses Segger to segment conformations of the [cardiac ryanodine receptor](https://www.ncbi.nlm.nih.gov/pubmed/28536302).
* June 2016 - Poster on SGIV, a large virus with multiple icosahedral layers, segmented using Segger, presented at [Gordon Research Conference in Hong Kong](https://www.grc.org/programs.aspx?id=10866).
* May 2016 - A paper in Nature on how [neurotransmitters](https://www.nature.com/nature/journal/v536/n7614/full/nature18961.html) work - nice segmentations using Segger.
* February 2016 - We published a paper on a new P22 virion asymmetric reconstruction, analyzed using Segger and [probabilistic modeling of fitted models](http://www.cell.com/biophysj/abstract/S0006-3495(15)02070-6).
* November 2015 - Segger was presented at the [NCMI 2015 Workshop](http://blake.bcm.edu/emanwiki/Ws2015).
* October 2015 - Update to v.1.9.2 (in Chimera Daily Build Oct 20 or later) includes some new tools: radial segmentation (rSeg), loop modeling using segmented regions (SegLoop), probabilistic modeling from multiple flexible fitting results (ProMod). See tutorials below for more information on how to use them.
* September 2015 - Segger is cited in a Nature paper on [eIF3](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4719162/), where segmented densities are used for focused classification.
* March 2015 - We used Segger to segment a [nuclear receptor complex](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4369429/). Challenging at low resolutions, had to use many maps and antibodies to identify various parts with certainty.
* June 2014 - Poster at [Gordon Research Conference on Cryo-EM, Girona, Spain](https://www.grc.org/programs.aspx?id=10866).
* January 2013 - Paper introducing Segger is one of the top cited papers between 2009-2013 in Journal of Structural Biology. Number of [citations](https://scholar.google.ca/scholar?um=1&ie=UTF-8&lr&cites=5459251964261931490) now at ~150 and counting. Thank you for citing Segger!
* October 2013 - Segger presented at [NCMI workshop on Cryo-EM methods](http://ncmi.bcm.edu/ncmi/).
* August 2012 - Segger presented at [The 6th Brazil School for Single Particle Cryo-EM, Socorro, Brazil](http://ncmi.bcm.edu/ncmi/software/segger/brazil%20school%20for%20cryoem).

