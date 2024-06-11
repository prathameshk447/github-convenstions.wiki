                                            #Web Server and Application server
                                            
                                            - Web Server

- web server- A computer system that hosts websites(web pages), runs web server software (Apache, Http, IIS) it need internet connection for connecting to the web server otherwise web clients cannot connect it. Typically web server hosts multiple website

- we will categorize web server into two parts -

- shared hosts-personal or small hosts where traffic is not more
- dedicated hosts-huge website with high traffic 

- web server works-
web client sends an http request to the web server it will request for some page or file , if the file is present on the web server it will send an immediate http response if it not present it will look up to an static database if it is not present on static db it will make a servlet request to the application server now application server comes in picture.

here the application server do its process finds a data in database or application server and sends a servlet response to the web server,now the web server  can send the response to the web clients. this is how web server works. application server require when there is a need of some intense processing that web server cannot handle.

- servlet- a servlet is a small java program that runs with the web server servlet receives an http request from web clients 

examples of web server-
-Apache http server
-Internet information service(microsoft)
                                             - Application Server
- Application server-
a server specifically designed to run applications, includes both hardware and software that provide an environment for programs to run

- it is used for 
-Running web applications
-hosting a hypervisor that manages virtual machines 
-distributing and managing software updates
-processing data sent from another server

- hypervisor-software programs that manages one or more virtual machines and help in create, start, stop and reset virtual machines 
                                          
- why we use application server
-provides processing power and memory to run demanding applications
-also provides the environment to run specific applications

                                             - Apache tomcat

- Apache tomcat-
-Tomcat is an open source web server that is developed by Apache software foundation
-it can handle both static and dynamic pages static pages are created using html and dynamic page can be created using Jsp and servlet 
-Tomcat serves the files through the http protocal
-It is used widely for hosting Java-based applications on the web. 
-It is built on Java technologies and implements the Java Servlet and Java Server Pages specifications.
