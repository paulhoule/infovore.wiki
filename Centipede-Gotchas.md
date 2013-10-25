The point of Centipede is to speed up developing command line apps.  Once you have a shell created,  you can add new commands to said shell with component scanning so you don't need to futz with the XML.

One trouble I'm running into with my current Eclipse is that when I'm cycling in eclipse,  changes to my applicationContext.xml don't seem to get actually seen by the app until I update the maven project.  Sometimes even then it doesn't seem to work but perhaps I'm a little composed.  I have a pile of Eclipse grievances and I am looking at evaluating the SpringSource Toolkit and other Java IDEs on the market.

Another one could be a head scratcher if you run into it,  you'll see

```
Exception in thread "main" java.lang.NoClassDefFoundError: org.springframework.beans.FatalBeanException
	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.instantiateBean(AbstractAutowireCapableBeanFactory.java:1007)
	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBeanInstance(AbstractAutowireCapableBeanFactory.java:953)
	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:487)
	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:458)
	at org.springframework.beans.factory.support.AbstractBeanFactory$1.getObject(AbstractBeanFactory.java:295)
	at org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:223)
	at org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:292)
	at org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:194)
	at org.springframework.beans.factory.support.DefaultListableBeanFactory.preInstantiateSingletons(DefaultListableBeanFactory.java:628)
	at org.springframework.context.support.AbstractApplicationContext.finishBeanFactoryInitialization(AbstractApplicationContext.java:932)
	at org.springframework.context.support.AbstractApplicationContext.refresh(AbstractApplicationContext.java:479)
	at org.springframework.context.support.ClassPathXmlApplicationContext.<init>(ClassPathXmlApplicationContext.java:139)
	at org.springframework.context.support.ClassPathXmlApplicationContext.<init>(ClassPathXmlApplicationContext.java:93)
	at com.ontology2.centipede.shell.CentipedeShell.<init>(CentipedeShell.java:28)
	at com.ontology2.ookaboo4cleo.Main.<init>(Main.java:8)
	at com.ontology2.ookaboo4cleo.Main.main(Main.java:20)
```

you can avoid this one proactively by writing something like

```
  <!-- 1.0 automatically scan classpath for apps -->
  <context:component-scan base-package="com.ontology2.ookaboo4cleo">
    <context:include-filter type="assignable" expression="com.ontology2.centipede.shell.CommandLineApplication" />
    <context:exclude-filter type="assignable" expression="com.ontology2.ookaboo4cleo.Main" />
  </context:component-scan> 
```

In your `applicationContext.xml` file.  Note that the first step tells the system to scan for CommandLineApplications.  Now,  centipede and friends have a Matryoshka architecture,  so all Centipede Shells,  including the Main application are also CommandLineApplications.  If you scan the class that you're in,  this causes something bad to happen which produces the message above.

The right thing to do is to either engineer things so this is taken care of automatically or to build a maven archetype that builds a JAR for a shelled application with the applicationContext.xml already figured out because somehow that file seems to have more accidents around it except for maybe the POM file.