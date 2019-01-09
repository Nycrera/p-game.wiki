# Deployment
Deployment is being done completely automatic. All you have to do is pushing your changes in the main repository. And then the deployment server should handle the rest.

Whenever a new push is done. This will trigger a post request to our deployment server using [Github WebHooks](https://developer.github.com/webhooks/). Deployment server awaits for this request 7/24 and when he got a request. The server will pull changes from this repository and make them sync with the live game server.