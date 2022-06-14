> After installation, the [Lightweight Diagrams Tutorial](https://github.com/kieler/KLighD/wiki/Lightweight-Diagrams-Tutorial) is recommended.

Installation
------------

In order to build up your own diagrams by means of KLighD we suggest to
install some of our provided features from our update site
<http://rtsys.informatik.uni-kiel.de/~kieler/updatesite/>:

-   KIELER Lightweight Diagrams – Developer Resources & Examples:  
    This feature includes KLighD's & KIML's runtime as well as a few
    developer tools (e.g. a convenient project wizard) and a few
    prepared example diagram synthesis implementations. Besides, all
    source bundles will be installed.  
    **Note**: *KIELER Lightweight Diagrams Demo Examples* is part of an
    older release as indicated by the timestamp in the version number.
    It is superseded by *Developer Resources & Examples.*
-   KIELER Layout – Graphviz support (optional):  
    This feature enables the employment of Graphviz' layouters, `dot` is
    very popular for simple graphs with edge labels. Note that employing
    Graphviz requires to also install the native library,
    see <http://www.graphviz.org/>
-   KIELER Layout – OGDF support (optional):  
    This feature enables the employment of OGDF' layouters,
    its `planarization` is the recommended algorithm for arranging UML
    Class Diagrams. The required OGDF Server Binaries will be
    automatically installed, too!

![](attachments/328115/8454150.png)

Create first diagrams
---------------------

In order to let the framework draw your desired diagrams for
representing given data we need to tell KLighD how to obtain nodes,
edges, and hierarchy levels from the provided data. To this end we need
to implement a so called *diagram synthesis*. Getting an initial stub of
such an implementation is most easiest done by means of our KLighD
*project wizard* (if the entry is not visible, switch the perspective or
close and reopen it, or simply choose Other... → KIELER Light-weight
diagrams):

![](attachments/328115/8978452.png)

Provide the source model type, e.g. via the 'Browse' button. Note that
the project containing that class must exist in the workspace or at
least any other workspace project must have this class in its class
path, e.g. via a *bundle dependency*. Otherwise it won't be offered by
the list of available classes. Of course you might alter the project's
name, the name of the diagram synthesis implementation and its
containing package. Finally choose your favorite implementation language
- we like Xtend very much for this
purpose! <img src="images/icons/emoticons/smile.svg" class="emoticon emoticon-smile" alt="(Lächeln)" /> If
you don't like to have a simple popup menu contribution for testing
purposes, uncheck the corresponding checkbox.

![](attachments/328115/8978453.png)

You will get the following implementation template, it is already
registered via KLighD's dedicated extension point (see the project's
plugin.xml).

![](attachments/328115/8978456.png)

Before starting with the implementation let us point you at some
[hints](http://www.eclipse.org/xtend/documentation.html) on using
[Xtend](http://www.xtend-lang.org)!

Create a `KNode` (via `createNode()`) for each element comprised by the
given instance `model` (usually called the business, domain, or semantic
model) of your data type, here `EPackage.` Add those nodes to the
children of `root`. Create a `KEdge` for each relation or link to be
contained in your diagram. Similarly to `createNode()` there
is `createEdge()` for that purpose. Set source and target node of those
edges accordingly, this will implicitly add the edges to the diagram
(via EMF's `EOpposite` mechanism). You can reveal an already created
node representing a certain domain element by calling
*domainElement*.`getNode()`, or simply *domainElement*.`node`. Have a
look
at [UML2UseCaseDiagramSynthesis](http://git.rtsys.informatik.uni-kiel.de/projects/KIELER/repos/pragmatics/browse/plugins/de.cau.cs.kieler.klighd.examples/src/de/cau/cs/kieler/klighd/examples/uml2/UML2UseCaseDiagramSynthesis.xtend), which
is part of
our [examples](http://git.rtsys.informatik.uni-kiel.de/projects/KIELER/repos/pragmatics/browse/plugins/de.cau.cs.kieler.klighd.examples/) project,
on how to do that. If you are interested in diagrams with nodes and
edges connected via ports (as depicted in Figure 2 in *Just Model! -
...*) have a look
at [CircuitDiagramSynthesis](http://git.rtsys.informatik.uni-kiel.de/projects/KIELER/repos/pragmatics/browse/plugins/de.cau.cs.kieler.klighd.examples/src/de/cau/cs/kieler/klighd/examples/circuit/CircuitDiagramSynthesis.xtend). For
convenience you might also want to import the examples project into your
workspace. Simply switch to the *Plug-ins* view and
import `de.cau.cs.kieler.klighd.examples` as *Source Project*, see
screen shot below.

Finally attach figure specifications to the nodes and edges, most
conveniently by means of the extension methods provided by the
`...Extension` classes - see the use case example on that, too. A
documentation of those methods in form of a list of all extension
methods sorted by the type they can be used with can be found
[here](http://rtsys.informatik.uni-kiel.de/~kieler/doc/extensions/index.html#collapsedefaultaddRectangleKNode). (And
yes, there is still some lack of documentation...)

![](attachments/328115/8978457.png) 

Invoking the diagram synthesis
------------------------------

Testing the diagram synthesis is most easiest done by means of the test
menu contribution created by the project wizard. Thus, start a test
*Eclipse Application* via *'Run As'*, e.g. via 'Run' in the main menu.
Import or create a project with some of your model data. If your model
format has been described by means of Ecore, you can open your model
with a matching EMF tree editor as shown in the following screenshot
(here we used the Ecore format itself, so we used an "arbitrary" Ecore
model
<img src="images/icons/emoticons/wink.svg" class="emoticon emoticon-wink" alt="(Zwinkern)" />).  
Open the context menu while an instance of your source model type is
selected, and hit the *Open ... diagram* entry. Btw.: The menu entry is
enabled as far as the selected elements are of your source model type.
Hence, there may be other ways (views or editors) to open the diagram
beyond those EMF tree editors.

![](attachments/328115/8978551.png)

Alternatively, you might want to create your own menu contribution. Here
are some instructions using the Eclipse 3.X API: Register a command with
some arbitrary id and a default handler. In the `execute()` method of
your handler call

``` java
DiagramViewManager.getInstance().createView(<<someId>>, <<someName>>, <<yourConcreteData>>, KlighdSynthesisProperties.emptyConfig());
```

This statements will open an eclipse view part showing your desired
diagram.` <<someId>>` is an the Id that can be used to access, update,
or close the view part later on programmatically, and `<<someName>>` is
the name of the view (shown at the view's tab), `<<yourConcreteData>>`
is an instance of the input type of your diagram synthesis
implementation. Via the last parameter some additional instructions can
be handed over. For those that are not yet familiar with Eclipse menu
stuff have a look on at a corresponding tutorial, e.g.
at [vogella.com](http://www.vogella.com/articles/EclipseCommands/article.html#firstcommand).

Exemplary diagram syntheses
---------------------------

Exemplary use case diagrams (created by
the [UML2UseCaseDiagramSynthesis](http://git.rtsys.informatik.uni-kiel.de/projects/KIELER/repos/pragmatics/browse/plugins/de.cau.cs.kieler.klighd.examples/src/de/cau/cs/kieler/klighd/examples/uml2/UML2UseCaseDiagramSynthesis.xtend)) and
circuit diagrams (created by the
[CircuitDiagramSynthesis](http://git.rtsys.informatik.uni-kiel.de/projects/KIELER/repos/pragmatics/browse/plugins/de.cau.cs.kieler.klighd.examples/src/de/cau/cs/kieler/klighd/examples/circuit/CircuitDiagramSynthesis.xtend)) are shown
in following screenshots, the source UML & Circuit models are part of
the examples project, too. In order to obtain those diagrams enable the
automatic diagram creation by activating *Visualize EMF tree editor
content (KLighD)* as shown below.  
![](attachments/328115/8978518.png) 

Then open the models and select one of its elements (open My.circuit
with the *Sample Reflective Ecore Model Editor*).

![](attachments/328115/8978459.png)![](attachments/328115/8978463.png)

Advanced diagram synthesis features
-----------------------------------

Now you might want to use some advanced features of KLighD diagrams,
like sophisticated figure styling or diagram synthesis options. Details
on that will follow soon, the `EcoreDiagramSynthesis`, which is in
charge of creating appealing class diagrams from Ecore models and which
you will also find in the examples project, illustrates those features
already. The following picture shows such a diagram and a list of
options for tailoring such diagrams in the side bar on the right.

![](attachments/328115/8978458.png)

Trouble shooting
----------------

-   Be sure to compile your Eclipse plug-in project with Java 5 or Java
    6 compatibility.
-   Increase the `perm memory` size with the VM
    argument `-XX:MaxPermSize=128M` (*Arguments* tab of your Eclipse run
    configuration) if you get a `PermGen space` exception.

Next Steps
----------

Follow the [KLighD Tutorial](https://github.com/kieler/KLighD/wiki/Lightweight-Diagrams-Tutorial) for more examples. 