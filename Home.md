# Welcome to the docker.multi.service.reverse.proxy wiki!


This project started out as a personal development research project during lockdown into finding a way to make SSL work between two containers in a multi service docker appliation. I was familiar with using Identity server and mostly oin windows, but wanted to use .NET core in a micrososervice environment and have all enviromnets secured as far as technology stack choices allowed.

The specific problem I had was in both requiring and then getting SSL/TLS operational between discrete MVC, API and Identity server services. The problem occured in token validation coming from the MVC call to API and then the API reaching out to ISrv in a sibling container. SSL fell apart at that point. 

I was faced with either flipping API-> IDSrv validateion with non SSL http calls or pushing IdSrv outside the container environment to a commonly addressible and secured place. I did't want that I wanted my entire containerised application and all its core services inside one VNET.

I also wanted to find out how to use NGINX as a reverse proxy to create a public facade for everything. the option ehre was to termiante SSL handling at the revrse proxy and make everytging inside the VNET not longer use SSL for transport. This was and remains what msot develoeprs will do. And I found out why. Its hard NOT to.








It then grew somewhat to then address a number of related issues when dealing with multi service applications in a micro-service environment.
