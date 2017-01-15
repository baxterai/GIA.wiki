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

Visualisation dependency files should be placed in the OpenGIA temp folder, and referenced via the parameter -tempfolder (def: same as OpenGIA exe folder). For example, "/home/systemusername/source/temp").

**NLP dependencies** (i.e scripts for NLP access) can be found here;

* [OpenGIANLPDependencies-07July2015.zip](https://sourceforge.net/projects/opengia/files/dependencies/OpenGIANLPDependencies-07July2015.zip) - OpenGIA NLP dependencies

NLP dependency execution scripts should be placed in the same folders as their respective natural language parsers (eg "/home/systemusername/stanford/parser/stanford-parser-2015-04-20").

**LRP dependencies** (i.e data for language reduction preprocessor) can be found here;

* [OpenGIALRPDependencies-07July2015.zip](https://sourceforge.net/projects/opengia/files/dependencies/OpenGIALRPDependencies-07July2015.zip) - OpenGIA LRP dependencies

LRP dependencies should be placed in a separate folder (def: "LRPdata"), and referenced via the parameter -lrpfolder (def: same as OpenGIA exe folder). For example, "/home/systemusername/source/LRPdata").


Source
---------
Source includes Linux makefiles, but for Windows compilation, see 'Microsoft Visual C++ Project Files' below.

* [https://github.com/baxterai/openGIA](https://github.com/baxterai/openGIA)
* [LICENSE.txt](https://github.com/baxterai/openGIA/tree/master/GIA/LICENSE.txt) - GNU Affero General Public License (version 3)


Binaries
---------
Linux use may require recompilation for internal dependencies. Windows binary may require [Microsoft Visual C++ 2010 Redistributable Package (x86)](http://www.microsoft.com/en-au/download/details.aspx?id=5555). Binaries require [GIArules.xml](https://sourceforge.net/projects/opengia/files/release-03October2016/OpenGIA-03October2016a-source.zip) from the corresponding source release to be placed in the working folder (e.g. folder containing OpenGIA.exe).

* [OpenGIA-03October2016a-binary-linux-x86_64.zip](https://sourceforge.net/projects/opengia/files/release-03October2016/OpenGIA-03October2016a-binary-linux-x86_64.zip) - OpenGIA Linux binary - x86_64 (03 October 2016)
* [OpenGIA-03October2016a-binary-windows-32bit.zip](https://sourceforge.net/projects/opengia/files/release-03October2016/OpenGIA-03October2016a-binary-windows-32bit.zip) - OpenGIA Windows binary - 32bit (03 October 2016)


Microsoft Visual C++ Project Files
---------
Project files do not include source (which should be downloaded separately and extracted side by side with the project).

* [OpenGIA-03October2016-VC++2010Project.zip](https://sourceforge.net/projects/opengia/files/release-03October2016/OpenGIA-03October2016-VC++2010Project.zip) - OpenGIA VC++ 2010 Project (03 October 2016)


Documentation
---------
Source documentation has been automatically generated using OpenCS (Code Structure Viewer), and is also available in HTML/SVG form (http://opengia.sourceforge.net/documentation)

* [GIASoftwareDocumentation-03October2016aDRAFT.pdf](https://sourceforge.net/projects/opengia/files/documentation/GIASoftwareDocumentation-03October2016aDRAFT.pdf) - GIA Software Documentation DRAFT (03 October 2016)
* [OpenGIAsourceAutoDocumentationBasicList-03October2016-html.zip](https://sourceforge.net/projects/opengia/files/documentation/OpenGIAsourceAutoDocumentationBasicList-03October2016-html.zip) - OpenGIA documentation - Basic Function Content (03 October 2016)
* [OpenGIAsourceAutoDocumentationDetailedList-03October2016-html.zip](https://sourceforge.net/projects/opengia/files/documentation/OpenGIAsourceAutoDocumentationDetailedList-03October2016-html.zip) - OpenGIA documentation - Detailed Function Content (03 October 2016)
* [OpenGIAsourceAutoDocumentationBasicClassList-03October2016-html.zip](https://sourceforge.net/projects/opengia/files/documentation/OpenGIAsourceAutoDocumentationBasicClassList-03October2016-html.zip) - OpenGIA documentation - Basic Class Content (03 October 2016)
* [README.txt](https://sourceforge.net/projects/opengia/files/documentation/README.txt) - Copyright information


Code Structure
---------

* [OpenGIA-03October2016-codeStructure.svg.zip](https://sourceforge.net/projects/opengia/files/codeStructure/OpenGIA-03October2016-codeStructure.svg.zip) - OpenGIA Code Structure (03 October 2016)
* [OpenGIA-03October2016-codeStructure.pdf](https://sourceforge.net/projects/opengia/files/codeStructure/OpenGIA-03October2016-codeStructure.pdf) - OpenGIA Code Structure (03 October 2016)
* [OpenGIA-03October2016-codeStructure-withFunctions.svg.zip](https://sourceforge.net/projects/opengia/files/codeStructure/OpenGIA-03October2016-codeStructure-withFunctions.svg.zip) - OpenGIA Code Structure - with Functions (03 October 2016)
* [OpenGIA-03October2016-codeStructure-withFunctions.pdf](https://sourceforge.net/projects/opengia/files/codeStructure/OpenGIA-03October2016-codeStructure-withFunctions.pdf) - OpenGIA Code Structure - with Functions (03 October 2016)
* [README.txt](https://sourceforge.net/projects/opengia/files/codeStructure/README.txt) - Copyright information


Examples
---------

Examples of Usage for OpenGIA can be found on the [[Examples]] wiki page. Example input can be found here;

* [OpenGIAexampleInput-03October2016.zip](https://sourceforge.net/projects/opengia/files/examples/OpenGIAexampleInput-03October2016.zip) - OpenGIA Examples
