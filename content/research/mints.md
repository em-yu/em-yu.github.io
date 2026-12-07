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

{{< figure src="/media/papers/mints-intro.gif" caption="" width="700">}}