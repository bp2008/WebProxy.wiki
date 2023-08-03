## Dashboard
The dashboard shows a brief summary of the current configuration, including details of what requests the server is configured to handle, and how they are handled.  

![screencapture-localhost-8080-2023-08-03-10_41_18](https://github.com/bp2008/WebProxy/assets/5639911/30df8e40-c2c0-4fc3-8ccf-648735e4d9b7)





## Entrypoint Editor
Entrypoints define how the web server listens for incoming network requests.  

![image](https://github.com/bp2008/WebProxy/assets/5639911/61d50f20-baff-4e5a-88b6-f6e8e5fde213)





## Exitpoint Editor
An Exitpoint is a web destination which a client wants to reach. This Admin Console is an Exitpoint, but an Exitpoint could also be another web server.  

![image](https://github.com/bp2008/WebProxy/assets/5639911/4d5e500b-e9e9-4b8c-8bf1-a7ab902b7cd2)





## Middleware Editor
A Middleware is a module which applies additional logic to Entrypoints or Exitpoints. A Middleware is typically used for access control or to manipulate default WebProxy behavior in some way, such as by adding an HTTP header to all responses.  

![image](https://github.com/bp2008/WebProxy/assets/5639911/8b91455a-57da-45c6-a4b4-4e8667461dc1)

## Proxy Route Editor
The Proxy Routes list defines which Exitpoints are reachable from which Entrypoints. In order for an Exitpoint to be reachable by clients, it must be bound to at least one Entrypoint via a Proxy Route.  

![image](https://github.com/bp2008/WebProxy/assets/5639911/9c3efec9-7250-49e9-b89e-a21237e46193)





## Built-in documentation
Click the `?` icon in the upper right to turn on/off built-in documentation throughout the admin console.  Use the documentation while you are learning, then keep it disabled for a cleaner interface.  

![image](https://github.com/bp2008/WebProxy/assets/5639911/a1ac7c6f-f1e1-457a-a43a-642f8df000cf)





## Light and Dark Themes
The admin console supports one light and two dark themes.  

![screencapture-localhost-8080-2023-08-03-10_41_54](https://github.com/bp2008/WebProxy/assets/5639911/35ec868b-7036-4923-bc8b-69eba3ba515b)
![screencapture-localhost-8080-2023-08-03-10_41_41](https://github.com/bp2008/WebProxy/assets/5639911/11c12f0d-edd2-4360-8695-91e08737a359)
![screencapture-localhost-8080-2023-08-03-10_41_18](https://github.com/bp2008/WebProxy/assets/5639911/30df8e40-c2c0-4fc3-8ccf-648735e4d9b7)
