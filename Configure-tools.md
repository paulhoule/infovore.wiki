** This material is relevant to Infovore 1.0 and 1.1;  the tools discussed here do not exist in Infovore 2**

#How configuration works

##Overview

Because :BaseKB is intended for use in both production and research it uses Spring as an infinitely flexibile configuration system. :BaseKB users can ditch Spring to use one-line simplified configuration or configure the system arbitrarily with Java code. 

##Simple Configuration

You are always free to write Java code to directly configure the basekb-tools

```java
GroundedSparqlConfiguration bkb=new SimpleBaseKbInstance("http://localhost:8890/sparql");
        
AnyQueryExecutionFactory sparql=bkb.getRawConfiguration().getSparql();
AnyQueryFactory queryFactory=bkb.getGroundedQueryFactory();
```

configures access to :BaseKB using the SPARQL Protocol at a given URI. 

##What gets configured

basekb-tools uses a connection to a SPARQL database in two distinct ways: 


1. to resolve names while rewriting queries
2. to run rewritten queries


By default, the query rewriter uses data from a copy of :BaseKB to resolve names. 

The RawConfiguration object contains configuration for the name resolution process, containing both a AnyQueryExecutionFactory and the named graph IRI at which :baseKB is installed. By default, this named graph is <http://rdf.basekb.com/public/baseKB>. 

It's possible, if you wish, to use a :BaseKB instance for name resolution and run queries against a different database that uses :BaseKB identifiers. 

As seen below, it is also possible to specify name prefixes that will automatically be added to queries by the rewriter. 

Configuration With Spring

The basekb-test and basekb-reports modules both use the DefaultSpringConfiguration object from basekb-core to create a 'connection' to :BaseKB. This object uses the Spring Framework to configure the objects necessary to connect with your database -- although Spring is one more thing to learn, it gives infinite flexibility for developers who are testing a special configuration. 

The following file, in basekb-core/src/main/resources/basekb-defaults.xml sets the default configuration, which attaches to a SPARQL endpoint at http://localhost:8890/sparql/, which is the default configuration used by :BaseKB. 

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
</beans>
```

Changing the Default Spring Configuration

The DefaultSpringConfiguration object searches the Java classpath for configuration files stored as resources. These are stored in the src/main/resources directory of the basekb-core module and copied into the classpath by Maven when you do mvn package or mvn install. 

The DefaultSpringConfiguration class first searches for a resource named basekb-local.xml. If it fails to find that file, it will use the resource file basekb-defaults.xml. If you wish to change the configuration, you should copy the defaults file to basekb-local.xml and edit the local file. 

If you're using a triple store other than Virtuoso, or if your triple store is on a different machine from the one you're running, you will need to change the IRI of the SPARQL endpoint. It is also easy to add additional prefix mappings if you're adding additional information to your triple store. 

## Configuration with Java Code

Note that Spring, in a general way, configures objects by calling constructors and methods. The underlying objects do not depend on Spring and you can configure them yourself in code. The following Java code is equivalent to the default configuration 

```java
RawConfiguration jConf=new RawConfiguration(
    new SparqlProtocol("http://localhost:8890/sparql")
);
                
AnyQueryFactory queryFactory=
    new GroundedQueryFactory(
        new JenaIRIGrounder(jConf),
        new HashMap<String,String>() {{
            put("basekb","http://rdf.basekb.com/ns/");
            put("public","http://rdf.basekb.com/public/");
            put("rdfs","http://www.w3.org/2001/01/rdf-schema#");
        }}
    );
                
AnyQueryExecutionFactory sparql=jConf.getSparql();
```