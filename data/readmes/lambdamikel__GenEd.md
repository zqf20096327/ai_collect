# GenEd  
An Editor with Generic Semantics for Formal Reasoning About Visual Notations, written in Common Lisp & CLIM 

#### Project Page: [www.michael-wessel.info/thesis.html](https://www.michael-wessel.info/thesis.html#gened)

## About

Another piece of Common Lisp & CLIM (Common Lisp Interface Manager)
legacy software from my quarter century-old Lisp archive :-) It still
works flawlessly in 2021. Tested with LispWorks 6.1 & CLIM on Ubuntu, 
32bit Motif port.

The program was written in 1996, as part of [my bachelor thesis
("Studienarbeit")](./studienarbeit.pdf) at Bernd Neumann's Cognitive
Systems Lab, University of Hamburg, Computer Science Department. The
work was supervised by Volker Haarslev, who had the idea to define the
visual syntax and semantics (of visual formalisms, or formally
specified visual languages) by means of Description Logics.

A key innovative feature was its capability to classify constellations
of graphical objects by taking advantage of the ABox realization /
ABox instance classification service of the CLASSIC Description Logic
system.  The visual syntax of graphical elements and constellations of
such elements could be defined by loading a CLASSIC knowledge base
into the system.  Such a knowledge base would contain definitions for
"visual formalisms", e.g., syntax definitions for Petri Nets, State
Machines, and ER diagrams, with definitions referring to geometric and
topological defining characteristics (e.g., a Transition in a Petri
Net is a Rectangle that is connected to Places, etc.) Topological
spatial relationships played a key role in these definitions.

Originally, Gened was hooked up to the CLASSIC Description Logic
System.  However, I have disabled that part of Gened in this release,
because I am not sure about the status of CLASSIC. I don't have the
sources, don't know how to get them, and don't want to spend the time
to get it going again. I might rather hook it up to our [Racer OWL &
Description Logic Reasoner](https://github.com/ha-mo-we) at some
point. So, the classification capabilities of Gened are not available
/ enabled in this release, but you can try hooking it up to CLASSIC
yourself if you like - uncomment the `knowledge` subsystem in the
`gened-sysdcl.lisp` if you manage to find the CLASSIC sources.

More [details about Gened can found in this
paper](https://www.michael-wessel.info/papers/vl96.pdf), and on [my
homepage](https://www.michael-wessel.info/gened.html).

*Please note that this was my first complex Common Lisp / CLIM
program, so the code is not very good, and my Lisp programming
capabilities have matured and advanced considerably since these early
days.*

The original Gened was developed with Allegro Common Lisp CLIM 2,
running on Sun (Classic, IPX and Sun-01) workstations. This pictures
are showing the original version; admittedly, the ACL version of CLIM
looks a bit nicer than the LispWorks one (see below): 

![gened-orig1](pics/gened2.gif)

![gened-orig2](pics/gened8.gif)

![gened-orig3](pics/gened14.gif)

![gened-orig4](pics/gened11.gif)


Today, in 2021, I am able to run this with LispWorks 6.1 on Ubuntu
Xenial, using the Motif32 port of CLIM. It doesn't look as great as
the original, but is mostly working fine (as long as you don't try to
resize the window; apparently, LispWorks CLIM has an issue with
satisfying the geometric layout constraints for sub-panes specified in
the `:layout` section of the `application-frame`; the ACL CLIM constraint
solver works much better):

![gened-new1](pics/gened-lw61-1.png)

![gened-new2](pics/gened-lw61-2.png)

![gened-new3](pics/gened-lw61-3.png)

![gened-new4](pics/gened-lw61-4.png)

![gened-new5](pics/gened-lw61-5.png)

![gened-new6](pics/gened-lw61-6.png)

![gened-new7](pics/gened-lw61-7.png)

![gened-new8](pics/gened-lw61-8.png)


## GenEd on a Symbolics Lisp Machine (2026)

![GenEd on Genera 8.3: the petri4 scene, with the topological relations from the Spatial menu in the info pane](pics/gened-genera-1.png)

![The fixed-petri6 scene with the concept labels of its CLASSIC classification (Parents), topological relations in the info pane, and the Spatial menu](pics/gened-genera-3.png)

![The same scene with the Reasoning menu; the classification itself needs the CLASSIC system, which is not part of this release](pics/gened-genera-4.png)

![The Tools menu](pics/gened-genera-5.png)

Thirty years after it was written, GenEd runs on a Lisp machine: Genera 8.3 and
its CLIM 2.0 on a Symbolics XL1200, here the
[Symbolics XL1200 core](https://github.com/MiSTer-devel/Symbolics-XL1200_MiSTer)
for the MiSTer FPGA. Genera's CLIM comes from the same CLIM 2 code base as the
Allegro CLIM that GenEd was written with, so the port is small. All changes are
behind `#+genera`; the LispWorks and Allegro versions are unchanged.

What Genera needed:

- `gened-genera-sysdcl.lisp` compiles and loads the files in the order of
  `gened-sysdcl.lisp`, and `genera-upload.sh` copies them to the machine by FTP.
- Pane options that Genera's CLIM 2.0 doesn't have (`:redisplay-after-commands`,
  `:textcursor`) are left out. The small panes get a `:max-height`, since Genera
  otherwise gives every pane the same share of the height, and the drawing pane
  gets scroll bars.
- Genera has fonts for some sizes of each family and face only, and signals an
  error for the others. At start-up, GenEd gives every missing style the font of
  the nearest size.
- The option and inspector dialogs use the textual dialog view, which on Genera
  shows the choices as words to click: Genera's CLIM fails on list-pane views.
- Genera's CLIM has no file selector: File > Load offers a menu of the files in
  the directory, and saving asks for a file name in the info pane. On Genera,
  scenes, objects and libraries have a file type (`.scene`, `.object`,
  `.library`), since its file system needs one.
- The grey GenEd logo can't be shown on the black and white console, so the
  label pane shows just the file name.
- `genera-patches.lisp` works around a CLIM bug: after a dialog window was closed
  under the pointer, the event dispatcher failed on every pointer movement.
- Select V starts GenEd.

![GenEd's inspector on Genera (Meta-click on an object): the dialog shows each choice as a word or pattern to click](pics/gened-genera-2.png)

To run it:

1. Give Genera a network address and log in at its console with `Login Lisp-Machine`.
2. Put GenEd on the machine. Either restore its distribution from
   [Symbolics-XL1200-Programs](https://github.com/lambdamikel/Symbolics-XL1200-Programs),
   which puts the sources and the compiled files in `SYS:CONTRIBUTED;GENED;`, or
   copy the sources from the PC with `src/genera-upload.sh <address>`, which puts
   them in `>lispm>gened>`.
3. In a Lisp Listener: `Load File SYS:CONTRIBUTED;GENED;SRC;GENED-GENERA-SYSDCL.LISP`
   (or `XL1200:>lispm>gened>src>gened-genera-sysdcl.lisp`), then
   `(fcl-user::load-gened)`, which compiles the files that have no binary yet:
   all of them after `genera-upload.sh` (a few minutes). Then press Select V, or
   type `(gened::gened)`.

The loader takes GenEd's directory from its own, so GenEd can be anywhere. The
CLASSIC classification stays disabled, as in the LispWorks version.

The port was done with Claude Code (Claude Opus 5.5), which drove the machine
over the network: typing at the Listener, reading screenshots, and fixing what
came up.

## Loading / Usage 

Adjust the logical pathname translations in `gened-sysdcl.lisp` to
match your environment. Then, simply do a load, and start the program
with `(gened::gened)`.

Enjoy! Lisp programs are written for eternity - 25 years are not that much for 
a Common Lisp / CLIM program ;-) 

