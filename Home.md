Welcome to the p-game wiki!

# About the game
## How to play this game?
// fill here with how to play game

# About the code/project

## Deployment
Deployment is being done completely automatic in this project. All you have to do push your changes in the main repository. And then deployment servers will handle the rest.

Whenever a new push is done this will trigger a post request to our deployment server using [Github WebHooks](https://developer.github.com/webhooks/). Deployment server awaits for this request and when it catches it will pull changes from the repository and make them sync with the live game server.
