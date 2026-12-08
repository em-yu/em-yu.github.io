---
title: "Machine In The Stack: CNC Machine Motion Programming at Execution Time"
date: 2026-10-10T12:26:00+01:00
journal: "ACM Symposium on Computational Fabrication (SCF) - 2026"
authors:
    - 
        name: "Emilie Yu"
        url: "https://em-yu.github.io"
    - 
        name: "Benjamin F Ancho"
        url: ""
    - 
        name: "Taneesha Panda"
        url: ""
    - 
        name: "Jennifer Jacobs"
        url: "http://jenniferjacobs.me/"
teaser: "mints-teaser.png"
bigTeaser: "figures/mints/mints-teaser.jpg"
bigTeaserCaption: "
We developed MINTS, a system to support machine motion programming at the planning stage and at the execution
stage. A) Users write motion scripts to plan motion as a queue of expressions, that can reference both user-defined variables
and machine state. B) When executed, a motion script forms a queue of commands described by the expressions, and each
expression is evaluated into linear move coordinates just before it is executed by the machine, allowing users to edit variables
during execution. Motion scripts can be triggered at any point, either canceling or interrupting current motion. C, D) We used
the system to implement six demonstrative workflows, including a program to fabricate pitchers with clay 3D printing.
"
summary: "
    MINTS is a system that allows the operator to describe machine instructions as dynamic expressions that can be modified during CNC execution. MINTS comprises a development environment for authoring machine behavior and a runtime to execute machine motion instructions while allowing modification of execution order and expression variables.
    "
publishPage: true
links:
    -
        label: "Paper"
        url: "/media/papers/Machine-in-the-stack-scf-26.pdf"
    -
        label: "Video"
        url: "https://vimeo.com/1235801447"
    -
        label: "DOI"
        url: "https://doi.org/10.1145/3828611.3845650"
    -
        label: "Code"
        url: "https://github.com/em-yu/mints"
---

MINTS is a system to control CNC machines like pen plotters and 3D printers.
{{< figure src="/media/papers/mints/mints-intro.gif" caption="" width="700">}}

In MINTS, people can write scripts in javascript that describe how the machine will move.
The `$goto` function queues a command for a linear interpolation move towards the provided target point.
This is similar to G0/G1 in G-code, except here we can pass not only numerical values, but also variables that refer to the application variables, such as the dip position here.


{{< figure src="/media/papers/mints/SHORTS-LANDSCAPE-1.gif" caption="" width="700">}}

Variables and presets allow defining variants of the same script, for instance in this case to record multiple dipping positions corresponding to different colored inks.
We can set values by jogging the machine, similar to how one might jog the Z axis of a CNC to zero it, but generalizing the practice to any variables within a motion script, not just axis origins.


{{< figure src="/media/papers/mints/SHORTS-LANDSCAPE-2.gif" caption="" width="700">}}

So far, this is still somewhat similar to what can be done through other parametric G-code generation systems. Where MINTS differs is in the additional flexibility it provides at *execution time*.

First, we allow flexibility over *when* a motion script is executed. A good example of this is with executing a dipping action during painting. MINTS allows executing the motion script for dipping at any point, by interrupting the main drawing execution. The motion script for the main drawing will be put on hold while the dipping script executes, then we will resume.
This lets me decide by observation when I believe the brush needs more ink, or a change in color.


{{< figure src="/media/papers/mints/ink-plot-dip-trigger-2.gif" caption="" width="700">}}

Second, we allow application variables to be changed during execution, and for the change to apply directly to subsequent motion commands.
For instance, in this painting example, it’s possible to change the amplitude of the noise value, causing the random wavy pattern to change across the drawing.
Here I gradually increased the amplitude to get larger waves

{{< figure src="/media/papers/mints/variable-edit-live.gif" caption="" width="700">}}

To do that, we use the keyword “self” within a goto command, to signify that the variable, here amplitude, should be queried right before that motion command is executed, not before.

For instance, this `for` loop schedules the drawing of multiple points along a horizontal line, with their vertical coordinate displaced depending on the value of an “amplitude” parameter. If amplitude is at zero we just get a line, if we set it to the max then we get a very wavy line.
Since I refer to amplitude through the self keyword, modifying amplitude during execution will allow me to set new values for the amplitude.

{{< figure src="/media/papers/mints/SHORTS-LANDSCAPE-3.gif" caption="" width="700">}}

To demonstrate what we can do when intervening across both planning and execution phases, we plugged MINTS to three different machines and documented 6 workflows, to expose qualities and limitations of the system in realistic fabrication use cases.

With MINTS and these demonstrations, we see concrete evidence that decision making in fabrication can meaningfully happen at all stages of the process.
In addition, we show that supporting human interventions at any time during that process helps in developing idiosyncratic fabrication methods.

{{< figure src="/media/papers/mints/SHORTS-LANDSCAPE-4.gif" caption="" width="700">}}

