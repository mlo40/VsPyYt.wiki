To add custom commands you need to open token.json, in which you will find this altough the program wil auto generate a load command for all models in vtube studio.

For ease of editing download [notepad++](https://notepad-plus-plus.org/) and install the jstool plugin
[guide for plugin install and use](https://www.javamadesoeasy.com/2016/12/how-to-format-json-in-notepad.html)

```
{
    "authenticationkey": "",
    "data": {
         "!spin": "spin(websocket,x,y,s)",
        "!reset": "mdmv(websocket,0.2,False,0,0,0,-76)",
        "!rainbow": "rainbow(websocket)"
    }
}
```
to add a command place a new line in data example 
```
{
    "authenticationkey": "",
    "data": {
        "!spin": "spin(websocket,x,y,s)",
        "!reset": "mdmv(websocket,0.2,False,0,0,0,-76)",
        "!rainbow": "rainbow(websocket)",
        "!Wanko": "mdch(websocket,'e218cebaea484533a7ca1584df3559b8')"
    }
}
```
this will automatically work next time you run the program also the commands are python functions all available functions can be found [here](https://github.com/mlo40/VsPyYt/wiki/functions)