KIELER Lightweight Diagrams (KLighD) allows you to develop 
visualizations for data structures quite easily. In this tutorial, we 
will install Eclipse and all the necessary components to develop KLighD 
visualizations before moving on to actually develop a visualization of a
 state machine:

![](attachments/result_3.png)

## Preliminaries
There are a few things to do before we dive into the tutorial itself. For 
example, to do Eclipse programming, you will have to get your hands on 
an Eclipse installation first. Read through the following sections to 
get ready for the tutorial tasks.

### Suggested Reading

Before moving on with this tutorial, it is a good idea to familiarize yourself with the KGraph data structure, which we have a tutorial about (sort of).

## Required Software
For this tutorial, we need you to have Eclipse installed:</p><ol data-hasbody="false" data-macro-name="excerpt-include"><li>Install <a href="http://eclipse.org/downloads" rel="nofollow">Eclipse</a>. For what we do, we recommend installing the Eclipse<strong> Modeling Tools</strong> (not Classic, not Java Developers).</li><li>Install the <em>KIELER KGraph Editing and Visualization</em> for this tutorial.<br><ol><li>Go to <em>Help &gt; Install New Software</em></li><li>Use either of our nightly update site at <a href="https://rtsys.informatik.uni-kiel.de/%7Ekieler/updatesite/nightly/pragmatics/" rel="nofollow">https://rtsys.informatik.uni-kiel.de/%7Ekieler/updatesite/nightly/pragmatics/</a> or one of the <a href="https://rtsys.informatik.uni-kiel.de/~kieler/updatesite/">releases</a>.</li><li>Check <em>KIELER Lightweight Diagrams - Developer Resources &amp; Examples</em> and finish the wizard.<br>
![](attachments/installation.png)

## Finding Documentation
During the tutorial, we will cover each topic only briefly, so it is always a good idea to find more information online. Here are some more resources that may prove helpful:</span></p><ul><li><a href="http://docs.oracle.com/javase/8/docs/api/" rel="nofollow">Java™ Platform, Standard Edition 8 API Specification</a><br>As
 Java programmers, you will already know this one, but it's so important
 and helpful that it's worth repeating. The API documentation contains 
just about everything you need to know about the API provided by Java.</li><li><a href="http://help.eclipse.org/juno/index.jsp" rel="nofollow">Eclipse Help System</a><br>Eclipse comes with its own help system that contains a wealth of information. You will be spending most of your time in the <em>Platform Plug-in Developer Guide</em>, which contains the following three important sections:<br><ul><li>Programmer's Guide<br>When
 you encounter a new topic, such as SWT or JFace, the Programmer's Guide
 often contains helpful articles to give you a first overview. 
Recommended reading.</li><li>References -&gt; API Reference<br>One of 
the two most important parts of the Eclipse Help System, the API 
Reference contains the Javadoc documentation of all Eclipse framework 
classes. Extremely helpful.</li><li>References -&gt; Extension Points Reference<br>The
 other of the two most important parts of the Eclipse Help System, the 
Extension Point Reference lists all extension points of the Eclipse 
framework along with information about what they are and how to use 
them. Also extremely helpful.</li></ul></li><li><a href="http://wiki.eclipse.org/Main_Page" rel="nofollow">Eclipsepedia</a><br>The official Eclipse Wiki. Contains a wealth of information on Eclipse programming.</li><li><a href="http://www.eclipse.org/resources/" rel="nofollow">Eclipse Resources</a><br>Provides forums, tutorials, articles, presentations, etc. on Eclipse and Eclipse-related topics.</li><li><a href="https://github.com/eclipse/elk/wiki" rel="nofollow">Eclipse Layout Kernel</a> <img src="https://rtsys.informatik.uni-kiel.de/confluence/s/-pq3vfr/8703/51k4y0/_/images/icons/emoticons/thumbs_up.svg" data-emoticon-name="thumbs-up" alt="(Daumen hoch)"> <img src="https://rtsys.informatik.uni-kiel.de/confluence/s/-pq3vfr/8703/51k4y0/_/images/icons/emoticons/warning.svg" data-emoticon-name="warning" alt="(Warnung)"><br>Documentation
 on how the layout infrastructure works and on how to write your own 
layout algorithms. This is our project, so if you find that something is
 unclear or missing, tell us about it!

## Setting Up Your Workspace
Once you have started your (possibly brand new) Eclipse installation, your 
workspace is completely empty. For this tutorial, however, we need a bit
 of sample code to work with:</p><ol><li><a href="https://github.com/kieler/KLighD/wiki/attachments/wiki-tutorials-klighd.zip" rel="nofollow">Download </a>the zip file with all our prepared tutorial plugins from our Stash. Unzip the file.</li><li>Open the context menu within the <em>Package-Explorer</em> (on the very left, right-click the empty space).</li><li>Select <em>Import</em>. Then chose <em>General &gt; Existing Projects into Workspace</em>.</li><li>Browse to the location where you unzipped the downloaded plug-ins. Check the check box in front of all the <code>de.cau.cs.kieler.tutorials.klighd.*</code> projects and press <em>Finish.<

![](attachments/import.png)

</li></ol><p>The imported projects contain a meta model for <a href="http://en.wikipedia.org/wiki/Turing_machine" rel="nofollow">Turing machines</a>.
 (You may notice that this tutorial thus also slips in a perfect 
opportunity to brush up on your knowledge of Turing machines. Consider 
it a public service and thank us later.) It does not model the tape or 
the head, only its states and transitions. It is these Turing machines 
that we will develop a visualization for over the course of this 
tutorial.

> Fixing Problems
>
> Should your projects be marked with a big red exclamation mark, there might be build path problems. To fix them, complete these steps with all such projects:
>
> * Right-click a project and select Properties.
> * In the dialog that opens up, navigate to the Java Compiler category.
> * Chances are that project-specific settings are enabled here. Disable them and click OK.
>
> If that wasn't the source of the problem, ask your advisor.


## Creating a Visualization
Now that we have the model of what we want to visualize, it's time to 
program the actual visualization. But first, let's take a minute to 
think about what we need to do here. Take a look at the following 
diagram:

![](attachments/klightd.png)

In our visualization, what we have is an instance of a Turing machine 
model, and what we want to end up with is a proper diagram that 
visualizes it. Of course, Lightweight Diagrams has not the slightest 
clue about what we want our diagrams to look like. That is where the <em>synthesis</em>,
 highlighted above, comes into play. The synthesis is what transforms an
 instance of our source model into a KGraph that Lightweight Diagrams 
knows how to render. (Along the way, KIELER Layout is invoked by KLighD 
to compute positions for all diagram elements.) However, the KGraph 
itself does not suffice to render the diagram: it only specifies its 
structure, but not its appearance. To specify the latter, we also need 
to augment our KGraph by KRendering information. See <a href="https://github.com/kieler/KLighD/wiki/The-KRendering-Notation-Model">its documentation</a> to learn more about what it can do.</p><p>Right, let's dive right in and develop our synthesis.</p>


## Adding a Visualization Project
<ol><li>Right-click in the <em>Package Explorer</em> and select <em>New</em> -&gt; <em>Other</em>. From the list, select <em>KIELER Lightweight Diagrams</em> -&gt; <em>KLighD Project</em>.

![](attachments/klightd_wizard_1.png)

</li><li>
Give your new project a proper name and select the base element of the model
 you want to visualize. Here's what you should enter here before 
clicking <em>Finish</em>:

![](attachments/klightd_wizard_2.png)

Note that we ask the wizard to create a menu item for files with the <code>.turingmachine</code> extension. Those will be the files we save our Turing machines in.</li></ol><p>

If you have followed these steps, the wizard will have created a new 
project. Let's take a minute to examine a few of the files in that 
project.

There are two source files in the <code>de.cau.cs.kieler.tutorials.klighd.turingvis</code> package. The first, <code>OpenDiagramHandler</code>, implements the logic required to open a KLighD view on a file or model element. The second, <code>TuringMachineDiagramSynthesis</code>, implements the skeleton of the synthesis we will be writing.

So now we have these two files lying around, which is nice. But KLighD 
doesn't know that it's supposed to invoke the synthesis to turn Turing 
machines into diagrams, and Eclipse doesn't know that it's supposed to 
display commands in context menus. That's what the <code>plugin.xml</code>
 file in the project's root directory is for. In there, the synthesis is
 registered with KLighD, and the menu command is registered with 
Eclipse.

## Programming the Visualization

We will now start filling in the synthesis skeleton, so open the <code>TuringMachineDiagramSynthesis</code> class:

```
/* Package and import statements... */
 
class TuringMachineDiagramSynthesis extends AbstractDiagramSynthesis<TuringMachine> {
     
    @Inject extension KNodeExtensions
    @Inject extension KEdgeExtensions
    @Inject extension KPortExtensions
    @Inject extension KLabelExtensions
    @Inject extension KRenderingExtensions
    @Inject extension KContainerRenderingExtensions
    @Inject extension KPolylineExtensions
    @Inject extension KColorExtensions
    extension KRenderingFactory = KRenderingFactory.eINSTANCE
     
     
    override KNode transform(TuringMachine model) {
        val root = model.createNode().associateWith(model);
         
        // Your dsl element <-> diagram figure mapping goes here!!
         
        return root;
    }
     
}
```
<div class="code panel pdl conf-macro output-block" style="border-width: 1px;" data-hasbody="true" data-macro-name="code"><div class="codeContent panelContent pdl"><div><div id="highlighter_551592" class="syntaxhighlighter sh-confluence  scala">

 
--

Note that this is not Java, but <a href="https://eclipse.org/xtend/documentation/index.html" class="external-link" rel="nofollow">Xtend</a>
 code. Xtend is a language that compiles to Java and has a bunch of 
nifty little features that make writing a synthesis easier. The main 
entry point of our synthesis is the <code>transform</code> method. As you can see, the method gets a <code>TuringMachine</code> instance and returns a <code>KNode</code>. That <code>KNode</code> will contain our actual diagram.</p>Note that this is not Java, but [Xtend](https://eclipse.org/xtend/documentation/index.html) code. Xtend is a language that compiles to Java and has a bunch of nifty little features that make writing a synthesis easier. The main entry point of our synthesis is the transform method. As you can see, the method gets a TuringMachine instance and returns a KNode. That KNode will contain our actual diagram.

### Visualizing States

Let's start by adding nodes for all states in the Turing machine.

1. Add a new method to your synthesis that transforms a State into a corresponding KNode: 
```
private def KNode transform(State state) {
    val stateNode = state.createNode().associateWith(state);
 
    return stateNode;
}
```
2. While this method does indeed create a node for the state passed to it, KLighD wouldn't know how to render it yet. Let's draw the node as a rounded rectangle by adding the following line before the return statement:
```
stateNode.addRoundedRectangle(4, 4, 2);
```
3. The only thing missing now is a label with the state's name:
```
stateNode.addInsideCenteredNodeLabel(state.name,
    KlighdConstants.DEFAULT_FONT_SIZE,
    KlighdConstants.DEFAULT_FONT_NAME);
stateNode.addLayoutParam(
    CoreOptions.NODE_SIZE_CONSTRAINTS,
    EnumSet.of(SizeConstraint.MINIMUM_SIZE, SizeConstraint.NODE_LABELS));
```
4. Now that we know how to transform states, we have to call our new method from the main transformation method. Replace the comment in its body with the following line of code:
```
model.states.forEach[ s | root.children += transform(s) ]
```

Let's see if our visualization works. Start your program and follow these steps:

1. Right-click the Package Explorer and select New -> Project.
2. In the dialogue, select General -> Project and click Next.
3. Give the project a meaningful name (Foo is a classic) and click Finish.
4. Right-click your new project in the Package Explorer and select New -> Other.
5. In the dialogue, select Example EMF Model Creation Wizards -> Turingmachine Model and click Next.
6. Give your Turing machine file a meaningful name (Bar.turingmachine is a classic) and click next.
7. As the Model Object, select Turing Machine, which is the root element of our model. Click Finish.
8. In the editor that opens, expand the first row. Make sure the Properties view is open by right-clicking in the editor and selecting Show Properties View.
9. Right-click Turing Machine and select New Child -> State. Give the state a name through the properties view, such as Wilhelm Tell. Also mark it as the initial state of the Turing machine.
10. Add another, non-initial state named Apple.
11. Save the file.

To test your visualization, you can right-click either the file in the Package Explorer or the Turing Machine row in the editor and select Open TuringMachine diagram. A KLighD view should open and display something like this:

![](attachments/result_1.png)

That's quite nice already, but we have no way to determine which of these states is the default. Let's add a hideously ugly background colour to initial states by changing the line that adds a rounded rectangle:

```
stateNode.addRoundedRectangle(4, 4, 2) => [ rect |
    if (state.initial) {
        rect.setBackgroundColor(210, 130, 210);
    }
];
```

The result should look something like this (I told you it was going to be hideous):

![](attachments/result_2.png)

### Visualizing Transitions

Now that we have our states, it's time to visualize transitions as well. It would be nice to just transform transitions leaving a given state while we're transforming that state. Let's do that:

1. Add the following code right before the `return` statement in the state transformation method:
```
stateNode.outgoingEdges.addAll(state.outgoingTransitions.map[ t | transform(t) ])
```
2. Of course, we will have to add a `transform` method for transitions now:
```
private def KEdge transform(Transition trans) {
    val transEdge = trans.createEdge().associateWith(trans)
 
    return transEdge;
}
```
3. Again, we need to tell KLighD how to render the label:
```
transEdge.addPolyline(2).addHeadArrowDecorator();
```
4. And the edge also needs a label that describes the transition:
```
// Add a label to the edge
val label = KGraphUtil.createInitializedLabel(transEdge);
val labelText = trans.trigger + " / "
           + trans.action + " "
           + trans.direction + " "
           + trans.newChar;
label.configureCenterEdgeLabel(labelText,
    KlighdConstants.DEFAULT_FONT_SIZE,
    KlighdConstants.DEFAULT_FONT_NAME);
```
5. What is missing now is to set the edge target to the node that represents the target state. There's a problem here, though: we don't even know if the target state already had a node created for it. Thus, we need to make sure it does:
```
transEdge.target = transform(trans.targetState);
```
6. This, however, results in a different problem: if the target state already had a node created for it, we now create another node. What we would need the state transformation method to do would be to first check if a node has already been created for a given state, and, if so, return that instead of creating a new one. It turns out that Xtend already supports this pattern. Change the method's declaration and its first line to the following:
```
private def create stateNode : state.createNode() transform(State state) {
    stateNode.associateWith(state);
```
Also, remove the return statement. Xtend now checks if we already created a node for the given state and, if not, execute the code in the method.  


Start your program again, open your Turing machine file and add an outgoing transition to your Wilhelm Tell state. Change the  properties 'New Char' and 'Trigger' to arbirtary characters (but not 0, since that translates to the ASCII char null and will kill your Label).  Set the Apple state as the transition's target state. Save the model and fire up a KLighD view. It should look something like this: 

![](attachments/result_3.png)

## Going Further

This concludes our little KLighD tutorial, but of course there's a lot you haven't seen yet. To go further, take a look at the other Wiki pages the examples described there. Also, try solving the assignment below, if you like.

### Assignment
In text files, lists can be written like this:
```
* Monday
  * Prepare lecture
  * Meeting
  * Prepare lecture again
* Tuesday
  * Throw away lecture
  * Prepare exam
    * Assignment 1
    * Assignment 2
    * Assignment 3
* Wednesday
  * Do nothing
```
Create a new project that provides a menu item that fires up a visualization for this kind of list format. The visualization should look something like this:

![](attachments/textvis.png)

1. Create a new KLighD Project that visualizes `String` instances. Let the wizard create a context menu item for files with the extension `textlist`.
2. The generated command handler will try to let the Eclipse Modeling Framework load the file. Replace this code with code that simply opens the file and reads its content into a `String`.
3. Write a synthesis that turns a `String` into a KGraph. You can use the synthesis from our tutorial as a template.

When parsing the string, you can simply assume that each level of the list gets indented by exactly two spaces, and that the text of each list item starts after an asterisk followed by a space. No need to build fancy error checking into your solution.
