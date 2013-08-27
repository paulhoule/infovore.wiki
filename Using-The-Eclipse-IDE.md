The Eclipse IDE is officially supported for Infovore.  We use the m2e plugin and have most of the eclipse-generated files checked into the version control.

If you have the plugin installed,  you can bring projects into eclipse using

File >> Import >> Maven >> Import Existing Project

then open the toplevel infovore source directory and import any modules you are interested in.  Whenever you make a change to the POM file,  or if Eclipse is acting confused,  it is helpful to left-click on the project in the Project Explorer and Select

Maven >> Update Project ...

