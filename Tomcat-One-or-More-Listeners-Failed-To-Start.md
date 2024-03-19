When Tomcat does not load an application because of "one or more listeners failed to start" and does not display any error messages as to why the application could not be loaded; then enable logging to the console Catalina related errors by adding the following to logging.properties file: 

`org.apache.catalina.core.ContainerBase.[Catalina].level=INFO`

`org.apache.catalina.core.ContainerBase.[Catalina].handlers=java.util.logging.ConsoleHandler` 

Reference [tomcat-one-more-listener failed to start](https://stackoverflow.com/questions/48639816/tomcat-one-or-more-listeners-failed-to-start)