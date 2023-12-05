# Documentation tool for Tuition Media System 
## Documentation :
Documentation in software engineering is the umbrella term that encompasses all written documents and materials dealing with a software product’s development and use. As a developer, our main aim is to write the best code we possibly can. We want our code to be best in class, easy to read, easy to use and that’s why we need documentation.

## Different Documentation tools :
There are different documentation tools for different programming languages such as,

* Doxygen (C, C++, C♯, D, Fortran, IDL, Java, Objective-C, Perl, PHP, Python, Tcl, and VHDL).
* Javadoc (Java)
* Docurium (Ruby). We are working with PHP & Laravel Framework. So we are going to choose between Doxygen and Javadoc.

**Comparison between Doxygen and Javadoc:**

## Advantages of doxygen:
* Supports the class diagrams for the hierarchies and the cooperation context, more summary pages, optional source-code browsing, additional tag support such as @todo on a separate page.
* Visualizes the relations between the various elements with the help of dependency graphs, inheritance diagrams and collaboration diagrams.
* Have consistency in source code documentation.
* Generate code structure using the undocumented source files.
* The documentation is extracted directly from the sources.
* It can be applied to GiHub/GitLab/Bitbucket .

## Disadvantages of doxygen:
* It’s difficult to setup but extremely usefull if the setup is successful.
* The HTML is not organized as well by default as JavaDoc’s.
* Inline classes and static members may need special flags to be included in documentation, and if user wants to generate a PDF he/she may has to deal with hassles of their distribution of Linux not having the needed pdflatex command (e.g. Ubuntu/Mint have had problems recently) so if he/she just apt-get install it and run , may get a screen full of errors even with a simple program.
* When installing the API, Doxygen setup is very difficult.

## Advantages of Javadoc:
* Javadoc Comments allow to see the method and the return value of that method on hover which saves time.
* Javadoc comments all the time for predefined classes designed by Oracle and this can save time of looking at the API for these classes.
* Allows other developers to read methods and get the general idea from the user method.

## Disadvantages of Javadoc:
* It can make code very messy. So, the user has to make sure the comments are concise but very detailed.
* If not written correctly then this could confuse everyone and cause mistakes for other developers code.
* It has limited features and ignores unknown tags.
* Takes time to write and needs to manage as code functionality changes.

## Conclusion:
After reviewing the advantages and disadvantages, we came to the conclusion that Doxygen is a better documentation tool than Javadoc. So, we will use Doxygen for documenting.