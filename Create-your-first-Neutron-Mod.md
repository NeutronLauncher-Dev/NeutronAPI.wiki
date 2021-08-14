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

1. 