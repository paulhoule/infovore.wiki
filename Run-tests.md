# Overview

The basekb-tests are a simple test suite that tests for correct name resolution and SPARQL querying against a copy of :BaseKB Lite or :BaseKB Pro.  Because :BaseKB Pro is several times larger than :BaseKB Lite,  you should probably attempt the tests against :BaseKB Lite before you run them against Pro.

The first step in running the tests is to load :BaseKB into a triple store of your choice.  By default,  the system assumes that you're running against a copy of OpenLink Virtuoso installed at the default location.  This is configured in the file 

```
basekb-core/src/main/resources/basekb-defaults.xml 
```

the contents of this file are

```xml
<?xml version="1.0" encoding="utf-8" ?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:util="http://www.springframework.org/schema/util"
       xsi:schemaLocation="
http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.0.xsd
http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util-2.0.xsd">
        <bean id="jenaSparqlProvider" class="com.ontology2.basekb.jena.RawConfiguration">
                <constructor-arg><bean class="com.ontology2.basekb.jena.SparqlProtocol">
                        <constructor-arg><value>http://localhost:8890/sparql/</value></constructor-arg>
                </bean></constructor-arg>
        </bean>
        <bean id="jenaIRIGrounder" class="com.ontology2.basekb.jena.JenaIRIGrounder">
                <constructor-arg><ref bean="jenaSparqlProvider"/></constructor-arg>
        </bean>
        <bean id="jenaGroundedQueryFactory" class="com.ontology2.basekb.jena.GroundedQueryFactory">
                <constructor-arg><ref bean="jenaIRIGrounder"/></constructor-arg>
                <constructor-arg><util:map map-class="java.util.HashMap">
                        <entry key="basekb" value="http://rdf.basekb.com/ns/" />
                        <entry key="public" value="http://rdf.basekb.com/public/" />
                        <entry key="rdfs" value="http://www.w3.org/2000/01/rdf-schema#" />
                </util:map></constructor-arg>
        </bean>
```

By default the basekb-tools will connect to a SPARQL protocol endpoint at http://localhost:8890/sparql/.  You can change this by copying this file to

```
basekb-core/src/main/resources/basekb-defaults.xml 
```

and editing the appropriate <value> element.

Once you have configured the tools,  you need to make sure these are incorporated into the system by rebuilding infovore

```
$ cd infovore
$ mvn clean install
```

and then running the tests

```
$ cd basekb-tests
$ mvn test
```
