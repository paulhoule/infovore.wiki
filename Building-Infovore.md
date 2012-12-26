Downloading basekb-tools

Get the latest release from [here](https://github.com/paulhoule/infovore/tags).

Building basekb-tools¶

The build process for basekb-tools is controlled by Maven. You'll need to install Maven on your computer as a prerequisite. basekb-tools have been tested on both Windows and Linux systems. 

There's a master POM file in the infovore directory, so you can build the whole package by writing 

```
$ mvn install
```

in that directory. This will not  run the tests in the basekb-tests directory, which expect that you have a correctly configured triple store containing :BaseKB.  If you wish to run these tests just do

```
$ cd basekb-tests
$ mvn test
```

# Including basekb-core in your project

Infovore is not currently in the central maven repository,  but once you do the install procedure above you'll find it is in your local repository,  in which case you can incorporate basekb-core into a maven project by adding

```
    <dependency>
      <groupId>com.ontology2</groupId>
      <artifactId>basekb-core</artifactId>
      <version>1.0</version>
    </dependency>
```

to the POM file.  This brings in all of the classes and resources required to use Grounded SPARQL in your applications. 
