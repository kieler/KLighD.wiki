_Please see the [Quick Start Guide](getting-started) for setup instructions and the [Lightweight Diagrams Tutorial](https://github.com/kieler/KLighD/wiki/Lightweight-Diagrams-Tutorial) for usage examples._

The Big Picture
===============

The KIELER Lightweight Diagrams (KLighD) project aims at offering
transient lightweight representations of models or parts of them,
without incorporating complex editing facilities like graphical
editors.  
Instead graphical or textual representations are to be synthesized from
a chosen fraction of a model base and dismissed if they are not needed
anymore. This way the Model-View-Controller paradigm (MVC) shall be
established at the users' front end of modeling tools. Although KLighD
is intended to address graphical as well as textual transient views, the
graphical ones are currently in the focus. The automatic arrangement of
those views (macro layout) is contributed by [ELK](https://www.github.com/eclipse/elk).
Next to a classical Eclipse-based implementation of KLighD (this repository), there is also a web-based implementation of KLighD for diagrams in standalone web applications or as part of the VS Code IDE with communication over the [Language Server Protocol](https://microsoft.github.io/language-server-protocol/) using [Sprotty](https://sprotty.org/), for more information on that see [klighd-vscode](https://github.com/kieler/klighd-vscode) and the [LSP part](https://github.com/kieler/KLighD/tree/master/plugins/de.cau.cs.kieler.klighd.lsp) in this repository.

Feel free to watch the following videos illustrating the idea and
possibilities of transient views of models:

-   <http://rtsys.informatik.uni-kiel.de/~kieler/videos/klighd/InstantModelBrowsingAnnotated.mp4>
-   <http://rtsys.informatik.uni-kiel.de/~kieler/videos/klighd/TextualModeling.mp4>
-   <http://rtsys.informatik.uni-kiel.de/~kieler/videos/klighd/SCT.mp4> (textual
    modeling continued)
-   <http://rtsys.informatik.uni-kiel.de/~kieler/videos/klighd/SCG.mp4>
-   <http://rtsys.informatik.uni-kiel.de/~kieler/videos/ptolemyViewer/PtolemyViewerHQ.mp4>

For details on the objectives of our KLighD framework have a look at the
above mentioned publication Just Model! – Putting Automatic Synthesis of
Node-Link-Diagrams into Practice (Sec. I, III, & V) first.

Related Publications:

-   Christian Schneider, Miro Spönemann, and Reinhard von Hanxleden.
    *Just Model!* – Putting Automatic Synthesis of Node-Link-Diagrams
    into Practice. In *Proceedings of the IEEE Symposium on
    Visual Languages and Human-Centric Computing (VL/HCC’13)*, San Jose,
    CA, USA, 15–19 September 2013. Original publication is available via
    [IEEE
    Xplore®](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=6645246)
    ([pdf](http://rtsys.informatik.uni-kiel.de/~biblio/downloads/papers/vlhcc13.pdf)
    / [bib](http://rtsys.informatik.uni-kiel.de/~biblio/cgi-bin/bibcgi.cgi?key=SchneiderSvH13)
    /
    [poster](http://rtsys.informatik.uni-kiel.de/~biblio/downloads/papers/vlhcc13-poster.pdf)).

-   Christian Schneider, Miro Spönemann, and Reinhard von Hanxleden.
    Transient view generation in Eclipse. In *Proceedings of the
    First Workshop on Academics Modeling with Eclipse (AcME)*,
    Kgs. Lyngby, Denmark, 2012. Original publication is available in the
    [joint proceedings of the co-located
    events](http://www2.imm.dtu.dk/conferences/ECMFA-2012/proceedings/PDF/ECMFA-2012-Workshop-Proceedings.pdf)
    on the [website of the 8th European Conference on Modelling
    Foundations and Applications
    (ECMFA'12)](http://www2.imm.dtu.dk/conferences/ECMFA-2012/proceedings/)
    ([pdf](http://rtsys.informatik.uni-kiel.de/~biblio/downloads/papers/acme12.pdf)
    / [bib](http://rtsys.informatik.uni-kiel.de/~biblio/cgi-bin/bibcgi.cgi?key=SchneiderSvH12a)).

Get the **[demo example](attachments/328115/12255233.zip)** DSL and
KLighD diagram synthesis shown at **[XtextCon
2015](http://xtextcon.org/)** as well as the test model from
[here](attachments/328115/12255233.zip)!

**Incorporated Technologies**

-   [The KRendering Notation Model](https://github.com/kieler/KLighD/wiki/The-KRendering-Notation-Model)
-   [The Eclipse Layout Kernel (ELK)](https://www.eclipse.org/elk/)
-   [Piccolo 2D](http://www.piccolo2d.org)

> [Instructions on how to prepare and publish a release](Release-preparation) 
