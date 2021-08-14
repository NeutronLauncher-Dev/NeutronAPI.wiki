Neutron Mod is written in Node.js, please ensure that you have the following environment before this:

* Node.js ^8.0
* npm
* An intelligent brain(as CAIMEO)

Next, go to the project directory and execute:

```powershell
npm i neutron_node
```
Next quote in the code:

```javascript

var neutron_node=require("neutron_node");
neutron_node.StartNeutron((Listener,CancelListener,Game)=>{
    Listener("PlayerMessage",(data)=>{
        Game.ExecCommand(`say ${data.sender}:${data.msg}`);
    });
});

```

In the above, StartNeutron is a function. When the connection between the Neutron plug-in and the main body is opened, the incoming callback function will be executed.

The callback function will return three values, Listener, CancelListener and Game.

**1. Listener**

Listener is a function used to subscribe events to the server. Only the subscribed events will be captured. The function prototype is as follows:

```javascript
function Listener(Event,callback)
//Event should be a monitored event, passed in as a string, callback is a callback function, the format is as follows:
function callback(data)
//When this event occurs, the callback will be called and the content will be stored in data (type is Object).
```
**2. CancelListener**

CancelListener is a function used to cancel the subscription to an event. Its function prototype is as follows:

```javascript
function CancelListener(Event)
//Event should be a monitored event, passed in as a string.
```

**3. Game**

Game is an object in which the game methods are stored. You can call the functions in this object to modify the game.

For how to use, please refer to the subsequent documents.