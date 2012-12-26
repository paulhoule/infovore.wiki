# Command Line Utilities 

basekb-tools uses the appassembler plugin in the basekb-apps and hydroxide-apps projects to create Unix shell and Windows BAT wrappers for applications implemented in Java.  These are build when you run

```
$ mvn install
```

on the whole project.

If you expect to use these commands often, you should add basekb-apps/target/appassembler/bin to your $PATH. Windows users have a choice of using the shell scripts with Cygwin or BAT files with CMD.EXE.  Both the basekb-apps and hydroxide-apps contain a ```path.sh``` shell script that,  included like so

```
$ source path.sh
```

will add the required directories to your path.

This page documents command line utilities that might be used for general work,  rather than command line utilities intended for the creation of :BaseKB Pro or Lite

## liveturtle

The liveturtle command requests RDF data from Freebase via the Linked Data API and formats it in Turtle to standard out. This data is similar to :BaseKB data, but is encoded differently. Unlike :BaseKB, use of the 'liveturtle' command is limited by the Freebase Terms of Service. 

The first and only argument is any valid Freebase identifier for a topic, for instance: 

Unix/Mac/Cygwin: 
$ liveturtle /en/frank_sinatra

Windows: 
$ liveturtle.bat /en/frank_sinatra
 



► Sign in to add a comment 

     
     

Terms - Privacy - Project Hosting Help 

Powered by Google Project Hosting 




--------------------------------------------------------------------------------
