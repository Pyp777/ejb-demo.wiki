# Ejb demo for openshift with wildfly 16
EJBDemoParent is parent project for build only.
It has 3 modules EJBDemoEJB, EJBDemoWEB, EJBDemoEAR
### EJBDemoEJB
Main java project with server beans.
MySessionBean with schedule call others beans.
MyMessageBean - queue 
MyTopicMessageBean1 and 2 - topic 
### EJBDemoWeb
Caller of server beans with 3 servlets:
/QueueServlet sends queue
/TopicServlet ... topic
/BeanServlet calls getData
There is beans installation file install-jms.xml also.
### EJBDemoEAR
Builds ear file.

In folder /cfg is standalone.xml config for deploy under wildfly.

All is build on the openshift by c2i into docker/openshift image.

Example servlet url
http://ejb-demo-someejbs.apps.us-east-2.online-starter.openshift.com/EJBDemoWEB/BeanServlet
or simply http://whatever/EJBDemoWEB/BeanServlet

