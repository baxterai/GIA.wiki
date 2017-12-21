OpenGIA Files
==========

Licensing
---------

This source code for OpenGIA has been released by BAI (http://www.baxterai.com) under the GNU Affero General Public License v3. The use of intermediary programs or interfaces including file i/o is considered remote network interaction. This does not imply such arrangements do not constitute derivative works.

See the [[License]] wiki page for further information on OpenGIA licensing including the Contributor License Agreement.


Dependencies
---------

OpenGIA requires a number of dependencies, and their installation instructions are provided on the [[Dependencies]] wiki page. Optional dependencies for OpenGIA are listed below;

**Visualisation dependencies** (i.e for OpenGL / vector graphics rendering) can be found here;

* [OpenGIAvisualisationDependencies.zip](https://sourceforge.net/projects/opengia/files/dependencies/OpenGIAvisualisationDependencies.zip) - OpenGIA visualisation dependencies

Visualisation dependency files should be placed in the OpenGIA output folder, and referenced via the parameter -outputfolder (def: same as OpenGIA exe folder). For example, "/home/systemusername/source/temp").

**NLP dependencies** (i.e scripts for NLP access) can be found here;

* [OpenGIANLPDependencies-19May2017.zip](https://sourceforge.net/projects/opengia/files/dependencies/OpenGIANLPDependencies-19May2017.zip) - OpenGIA NLP dependencies

NLP dependency execution scripts should be placed in the same folders as their respective natural language parsers (eg "/home/systemusername/stanford/parser/stanford-parser-2016-10-31").

**LRP dependencies** (i.e data for language reduction preprocessor) can be found here;

* [OpenGIALRPDependencies-21December2017.zip](https://sourceforge.net/projects/opengia/files/dependencies/OpenGIALRPDependencies-21December2017.zip) - OpenGIA LRP dependencies

LRP dependencies should be placed in a separate folder (def: "LRPdata"), and referenced via the parameter -lrpfolder (def: same as OpenGIA exe folder). For example, "/home/systemusername/source/LRPdata").


Source
---------
Source includes Linux makefiles, but for Windows compilation, see 'Microsoft Visual C++ Project Files' below.

* [https://github.com/baxterai/openGIA](https://github.com/baxterai/openGIA)
* [LICENSE.txt](https://github.com/baxterai/openGIA/tree/master/GIA/LICENSE.txt) - GNU Affero General Public License (version 3)


Microsoft Visual C++ Project Files
---------
Project files do not include source (which should be downloaded separately and extracted side by side with the project). Binaries require [GIArules.xml] from the corresponding source release to be placed in the input folder (e.g. folder containing OpenGIA.exe).

* [OpenGIA-19May2017-VC++2010Project.zip](https://sourceforge.net/projects/opengia/files/IDE/OpenGIA-19May2017-VC++2010Project.zip) - OpenGIA VC++ 2010 Project (19 May 2017)


Documentation
---------

* [GIASoftwareDocumentation-03October2016aDRAFT.pdf](https://sourceforge.net/projects/opengia/files/documentation/GIASoftwareDocumentation-03October2016aDRAFT.pdf) - GIA Software Documentation DRAFT (03 October 2016)


Examples
---------

Examples of Usage for OpenGIA can be found on the [[Examples]] wiki page. Example input can be found here;

* [OpenGIAexampleInput-03October2016.zip](https://sourceforge.net/projects/opengia/files/examples/OpenGIAexampleInput-03October2016.zip) - OpenGIA Examples
