# Explorer
> _Class that can be accessed from anywhere in the application and contains all its available entities_

## GameAccessor
> _Controls all processes related to the game mechanics and its players_

## WebSocketAccessor
> _Сontrols the connection of users to the game via WebSocket_

## WebSocketManager
> _Wrapper class for WebSocketAccessor that handles formatted user events_
### ServerEvents

## BotAccessor
> _Controlls the Telegram bot_


# Base
> _Сontains wrappers or base classes of entities formatted for convenient work with the application_


# Core
> _Contains everything for aiohttp server_


## Views
Directly handles user requests by Views

### MiniAppView
Processes the MiniApp request and returns the builded front-end

### WebSocketView
Processes the WebSocket connection and pass data to the WebSocketManager


## Routes
Binds Routes to their Views, and setup middlewares


## Middlewares
Contains a middlewares for aiohttp server



