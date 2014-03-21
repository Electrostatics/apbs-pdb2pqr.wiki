#### Tues Morning, part 1 (9-10):
APBS ”Math bit”  
APBS/PDB2PQR overview – high level software purpose (workflow)  
Software front end vision– web and command line (big picture goal for use); how do we want people to use it, how do we offer it….  Current vs planned architecture?  
Goals:  
* Python should run all of the tools and source files  
 * Git arg parsing – “apbs build; apbs …;”
* Get rid of stupidity (remove maloc – not required by PMG)

#### Tuesday Morning, part 2 (10:30-11:30, no Nathan):
Support (list/forum/GitHub Issues and Jira/etc.)  
* Mailing list currently on sourceforge (ok for now)
* Other options:
 * Host on our own – druple, discourse
 * Use existing – stackexchange, etc?
* Let’s keep this in mind, for future change  

Testing (unit/system/integration/etc.) – Keith and Kyle   
* no testing exists, scons has command line option testing  
* add unit tests as you write things (for library stuff)  
* Python layer – use nose?  - need to know code big picture (need to know the plans for using python – what are the gpu plans?)  

Build (cmake vs. scons, and what would still need done for scons)  
* Scons – quick to implement and maintain; finds numpy headers; implemented for pdb2pqr in branch (to be merged)
* cmake – handles openmp/mpi better?
* APBS – switch to scons, too?  What about windows????

Release procedure  
* Who is making the release?  (Keith will)

Release sites: github and SF.net  

Bugs/features – prioritize?  
* Get rid of maloc?

####Tuesday Afternoon, part 1 (2:30 – 3, no Nathan?):  
*Roadmap for incremental merging  
![white board:](https://raw.github.com/Electrostatics/apbs-pdb2pqr/gh-pages/img/apbs-vmd.jpg)
![white board:](https://raw.githubusercontent.com/Electrostatics/electrostatics.github.io/master/images/roadmap_march2014.jpeg)

*Priorities – get releases out:  PDB2PQR 1.9 & APBS 1.5  

####Tuesday Afternoon, part 2 (3:00-4:00):
How to include APBS into PDB2PQR (same for PDB2PKA): slowly and carefully after next two releases

####Wednesday Morning (8:00-10:00, no Liz/Nathan 8:30-9:00):
Web site overhaul (update by Ira)
* Top menu should be welcome, downloads, getting started – link to details
 * Getting Software
  *Welcome
  *Downlaods and webservers
   *PDB2PQR
   *APBS
  *How do I get my structure?
  *Calculating Electrostatics
   *Basic
  *Vis results
   *PyMol
   *VMD

GPU support (Peter & Keith) – accelerator stuff
* Implemented with CG solver, but not converging
* Implementing GaussSidel – contribute back to CUSP
* Crap GPU implementation by 4/1/2014 – if we can

Branding for APBS/PDB2PQR
* Similar software: Delphi, zap (openeye), charmm, amber (solvation and electrostatics software)
* APBS Solvation and Electrostatic Software Suite (assign to Nathan)
* Make new organization page on github (assign to Nathan)
 * Will involve moving the github repository, so need a “drop dead” date for changes.
*New solvers to include?
 *Boundary element software to implement (U of MI)
*New solver incorporation (SMPB: finite-ion model/Harris paper, multi gird boundary conditions)

####Wednesday Afternoon (1:00-2:30, no Keith 1:00-1:30):
PDB2PKA/PDB 2.0 – doable by 8/1 provided Keith has 1 week to work on it and Keith/Liz help with the makefile issues.

Web page hierarchy – what/how 
* How do I get my structures read?  Should link to “Basic PDB file operations”
 * Getting structures ready - 3 steps:  basic pdb file operation, assigning tritiation states with propka (optional step but something everyon should do), and getting ligand (link to ligand parameterization page)
 * Web vs command line
* Calculating electrostatics:  what (basic types of calculations), how: use APBS 
 * Web vs command line
 *Visualization
*Ira – create pages, and then add issues and assign them to Nathan/Liz
*Nathan – add in wiki page for github to post notes/pictures

Documentation merge release branches
* Non web based verion of the documentation
* Merge gh-pages into trunk before next release, so available in the release
* From the Trunk, need to merge the doc directory into the gh-pages branch, so it links into the programmers guide (show doxygen pages)

Visualization goals – new techniques and file formats are needed for flexibility
* Pymol, jmol, vmd, pmv, chimera, avagadro
* No new novel visualizations
* Opendx file output (grid mapped data) – simple to write an opendx to .nrrd file converter to try in other tools
* Memory issues:  io speed; gzipped version written; running in parallel – and combining files later; 30 gigs (1300x1300x1300) ascii, double type!
* hdf is supported in other molecular packages

Meshing/Cleaver (need Liz)
* are there better ways to build meshes for fetk
* currently based on molecular structure
* want to be built on function that spits out value between 0-1.  Mesh this function, respecting the gradient/interface – segment the volume based on this function.
* Apbs “mg-dummy” calculation to write out a map, set up a really high grid dimension, write out a smol surface, threshold on that, try cleaver.

pKa bug/question (need Liz)
* Could just remove the protein instead?  Don’t worry about this Liz/Keith – focus on pymol plugin bug

Python interface
* See Nathan’ python implementation: sandbox/baker
 * Reads .in file for use with APBS, but does not call APBS
 * Kyle likes this, but would suggest replacing tokenizer with ply
 * Easy to extend
 * Test.py code replaces routines.c in apbs code – create object and pass onto something else
* Routines.c – simple api for APBS library – highest level granularity of APBS code.  Each chunk in routines.c should be replaced with a python function (ugliest functions in the whole software base)
* Python command structure/layer 
Next meeting?  June – it’s on the calendar

####Thursday Morning (8:00-11:50):
Tracking support requests
* Process:  Nathan will take first pass, Liz will add as issues
* We can use the issue url to give to user to track progress
* Need to migrate jira issues over
Build issues
* Keith needs a windows machine to build releases – talk to Tim
Response philosophy 
* Good customer service model is important
* Need to respond quickly to user request
* Regular feedback is important
* Keith/Liz – make sure you are on the mailing lists!
Geoflow explanation (see notes)
* New features in APBS move in, in stages, geoflow came in from some students in fortran.
* Reason for sandbox, boundary elements and geoflow are examples of this.
* Laplace beltrami equation describes something called geoflow 	