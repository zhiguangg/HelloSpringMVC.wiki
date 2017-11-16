Welcome to the HelloSpringMVC wiki!

## Introduction

  This is a SpringMVC Maven project based on http://o7planning.org/en/10129/spring-mvc-tutorial-for-beginners. It used Java Configuration, so there's no web.xml file. 

## Requirements

  * JDK 8
  * Maven 3.5.2
  * Eclipse Oxygen Release (4.7.0)
  * Spring 4.3.1.RELEASE
  * WildFly 10

## Steps

  * File->New->Maven Project. leave Create simple project unchecked ->next->catalog:internal;webapp 1.0->next ...->finish
  * add maven-compiler-plugin to solve jdk version issue, 1.8
  * create a java folder under src/main
  * maven->update project. make sure project facets set java compiler to 1.8
  * add servlet library in pom.xml
  * go to workspace->HelloSpringMVC project->.settings, edit org.eclipse.wst.common.project.facet.core, set version to 3.1
  * add spring-core, spring-web, spring-mvc dependencies to 5.0.0.RELEASE  
  * delete web.xml 
  * make sure tomcat plugin dependency is added 
  * maven->update project. run as->clean. run as->install. run configuration->goal tomcat7:run
    alternatively, remove tomcat dependency in pom.xml, run as->clean. run as->install. run on server->choose WildFly10
  * access by http://localhost:8080/HelloSpringMVC/hello


