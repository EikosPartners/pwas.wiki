![](https://github.com/EikosPartners/jscatalyst/blob/master/static/ep-logo-yellow.png)
# PWAs

Separate Progressive Web Applications (PWAs) that function as micro frontends to facilitate advanced window management for the financial desktop.


## What is a Progressive Web Application?

[Progressive Web Applications](https://developers.google.com/web/progressive-web-apps/) provide users with a platform that has the accessibility of the web with the reliability of a desktop application. A PWA's performance is not dependent on the overall quality of your wifi connection as it uses service workers and data caches to launch core frontend features. This means that a user has the ability to continue using the application on the go or in areas with poor internet connections. By locally storing key frontend features and a recently updated cache of data, a PWA starts up very quickly, providing the best user experience. Lastly, since a PWA lives on the user's desktop, it is not restricted to the size of a window, instead, it makes use of the full screen; creating a unique, customizable and dynamic user experience. 

## What are Micro Frontends?

Micro frontends are fully encapsulated application features that function with complete independence from other features. This UI development schema extends the benefits of microservice architectures and provides an optimal solution to the restricted scalability of traditional monolithic, single stack applications. There are several advantages to using the micro frontend design for large scale product development:

- **Flexibility**: Micro frontends are language agnostic since they are developed separately. This means that each team has the freedom to use the language and/or framework of their choosing in the developmemnt of their feature.  

- **Innovation**: By building fully encapsulated features, development teams can fix, change and improve their code without fear of breaking other portions of the applications. This allows for faster development of more expansive iterations.  

- **Deployment**: Individual features can have different development schedules that do not require simultaneous deployment with other application features. 

- **Testability**: Narrows the scope of testing, which allows for more precise and extensive code examination that provides a higher level of confidence in a deployed feature. 

- **Scalability**: The independent nature of each micro frontend allows existing teams to scale their code as they see fit. It also provides an optimal setting for quickly on-boarding new team members as they only need to learn their assigned feature rather than the application's entire codebase. 

- **Performance**: A frontend composed of multiple independent features can load each component separately, greatly improving the user experience. This allows users to navigate the application before slower features finish loading as opposed showing the user a loading screen that greatly detracts from the user experience. Thus users can interact with the faster components until the slower features finish loading and seamlessly integrate themselves into the application. 

While developing an application using micro frontends clearly has its benefits, it requires a high level of communication. Features must maintain a consistent and uniform style and appearance and a pre-defined messaging structure to facilitate communication between them. 

For more information about Micro Frontends, check out this [article](http://www.eikospartners.com/blog/micro-frontend-architecture-and-fintech-apps-why-its-the-way-forward). 