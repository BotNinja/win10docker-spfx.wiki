## Background
So Waldek did an amazing job of creating a [Docker image](https://github.com/waldekmastykarz/docker-spfx) for SharePoint Framework developement which helps in saving a lot of time for developers in terms of preparing the dev environment and running/loading up that environment everyday. 

He explained this on a Mac and I thought to give it a shot on a **Windows 10 (Enterprise) VM** inside **Azure** as most of the enterprise customers would be following this approach. This path led me to few challenges and this wiki talks about those challenges and their resolution.


This article assumes you have a some knowledge of dockers and SharePoint Framework Developement. Also go and check Waldek's [blog](https://blog.mastykarz.nl/sharepoint-framework-docker/) and [SharePoint PnP Webcast](https://dev.office.com/blogs/using-docker-in-sharepoint-framework-development) for a demo.

## Lets do it
1. Lets create a Windows 10 VM inside Azure. I am used [Azure Lab Services](https://docs.microsoft.com/en-us/azure/lab-services/) (formally known as DevTest Labs) using **Visual Studio Community 2017 on Windows 10 Enterprise N (x64)** base image.