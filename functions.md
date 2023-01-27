Quick message: Never remove or change websocket in the functions.

List of functions:
+ [Get Model Information](https://github.com/mlo40/VsPyYt/wiki/functions#get-current-models-information)
+ [Get Token and Authenticate](https://github.com/mlo40/VsPyYt/wiki/functions#get-token-and-authenticate-with-token)
+ [Get Get Traking Parameters](https://github.com/mlo40/VsPyYt/wiki/functions#get-tracking-parameters)
+ [Get VtubeStudio statistics](https://github.com/mlo40/VsPyYt/wiki/functions#get-statistics-of-vtube-studio)
+ [Get Api state](https://github.com/mlo40/VsPyYt/wiki/functions#get-api-state)
+ [Get VtubeStudio directory's](https://github.com/mlo40/VsPyYt/wiki/functions#get-vtube-studio-directorys)
+ [Get Hotkeys](https://github.com/mlo40/VsPyYt/wiki/functions#get-hotkeys)
+ [Get List of all Models](https://github.com/mlo40/VsPyYt/wiki/functions#list-models)
+ [Get Item list](https://github.com/mlo40/VsPyYt/wiki/functions#get-item-list)
+ [Get Expression State](https://github.com/mlo40/VsPyYt/wiki/functions#get-expression-state)
+ [Get scene lighting overlay color](https://github.com/mlo40/VsPyYt/wiki/functions#get-scene-lighting-overlay-color)
+ [Change Current Model](https://github.com/mlo40/VsPyYt/wiki/functions#change-current-model)
+ [List all Current Model Art Mesh data](https://github.com/mlo40/VsPyYt/wiki/functions#list-and-get-data-of-all-art-meshes-in-model)
+ [Move Model](https://github.com/mlo40/VsPyYt/wiki/functions#move-model)
+ [Change Model Color](https://github.com/mlo40/VsPyYt/wiki/functions#change-model-color)
+ [Check if face is detected](https://github.com/mlo40/VsPyYt/wiki/functions#check-if-face-is-detected)
+ [Asking user to select ArtMeshes](https://github.com/mlo40/VsPyYt/wiki/functions#asking-user-to-select-artmeshes)
+ [Request execution of hotkeys](https://github.com/mlo40/VsPyYt/wiki/functions#request-execution-of-hotkeys)
+ [Set Expression State](https://github.com/mlo40/VsPyYt/wiki/functions#set-expresion-state)
+ [Load Item](https://github.com/mlo40/VsPyYt/wiki/functions#load-item)
+ [Remove Item](https://github.com/mlo40/VsPyYt/wiki/functions#remove-item)
+ [Control Item and Item Animation](https://github.com/mlo40/VsPyYt/wiki/functions#control-item-and-item-animation)
+ [Move Item](https://github.com/mlo40/VsPyYt/wiki/functions#move-item)

# Get token and authenticate with token
`token(websocket) and authen(websocket,authtoken)`<br/>
The function returns a token when called.
Data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#authentication)<br/>
```
authtoken = await token(websocket)#gets token
authen(websocket,authtoken)#uses token to authenticate session
```

# Get tracking parameters
`gettrackparam(websocket)`<br/>
I have not used this parameter, so I do not have an example.
Data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#requesting-list-of-available-tracking-parameters)<br/>

# Get current models information
`getmd(websocket)`<br/>
You can use the code below to get specific data about the model.
Data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#getting-the-currently-loaded-model)<br/>
```
model1 = await getmd(websocket)
model1id = model1["data"]["modelID"]#note this can also be used in the other fuctions  
print(model1id)
```

# Get statistics of vtube studio
`getstat(websocket)`<br/>
You can use getstat to get statistics about your VTube Studio session, for example, uptime (how long the program has been running).
The data that the function handles can be found on this [page](https://github.com/DenchiSoft/VTubeStudio#getting-current-vts-statistics)<br/>
```
stat = await getstat(websocket)
statistic = stat["data"]["uptime"]
print(statistic)
```

# Get api state
`getapi(websocket)`
This function will give you relevant information about the API. 
The data that the function handles can be found on this [page](https://github.com/DenchiSoft/VTubeStudio#api-details)<br/>
```
print(await getapi(websocket))
```

# get vtube studio directory's
`getvtsfolder(websocket)`<br/>
If you use this function, the console will print out all information about the VTube Studio directory. You can also use the code below to get specific data. 
The data that the function handles can be found on this [page](https://github.com/DenchiSoft/VTubeStudio#getting-list-of-vts-folders)<br/>
```
stat = await getvtsfolder(websocket)
bg = stat["data"]["backgrounds"]
items = stat["data"]["items"]
models = stat["data"]["models"]
print(bg)
print(items)
print(models)
```

# get hotkeys
`gethotkeys(websocket,mdid)`<br/>
I have not used this parameter, so I do not have an example. 
The data that the function handles can be found on this [page](https://github.com/DenchiSoft/VTubeStudio#requesting-list-of-hotkeys-available-in-current-or-other-vts-model)<br/>

# Get scene lighting overlay color
`getloc(websocket)`<br/>
Returns scene color information
Data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#getting-scene-lighting-overlay-color))<br/
```
print(await getloc(websocket))
```

# Get Expression State
`getexstate(websocket,expressionfile,detail)`<br/>
Data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#requesting-current-expression-state-list)
```
print(await getexstate(websocket,"mycooolexp.json",true))
```

# Get Item list
`getitem(websocket,includeAvailableSpots,includeItemInstancesInScene,includeAvailableItemFiles,onlyItemsWithFileName,onlyItemsWithInstanceID)`<br/>
Data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#requesting-list-of-available-items-or-items-in-scene)
```
print(await getitem(websocket,False,False,True,"",""))
or
payload1 = [itemname,item2name]
payload2 = [instanceid,instanceid]
getitem(websocket,False,False,True,payload1,payload2)
```

# Check if face is detected
`facecheck(websocket)`<br/>
Data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#checking-if-face-is-currently-found-by-tracker)
```
print(await facecheck(websocket))
```

# list models
`listvtsmodel(websocket)`<br/>
If you use this function, the console will print out data about all models loaded in VTube Studio. You can also use the code below to get specific data. 
The data that the function handles can be found on this [page](https://github.com/DenchiSoft/VTubeStudio#getting-a-list-of-available-vts-models)<br/>
```
md = await listvtsmodel(websocket)
num = md['data']['numberOfModels']
for i in range(num):
    print(md['data']['availableModels'][i]['modelName'])
    print(md["data"]["availableModels"][i]["modelID"])
```

# Set Expresion State
`ExpresState(websocket,expressionFile,state)`<br/>
Data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#requesting-activation-or-deactivation-of-expressions)
```
ExpresState(websocket,"ligma.json",True)
```

# Request execution of hotkeys
`ExHotkey(websocket,hotkeyid,itemInstanceID)`<br/>
Executes hotkeys.
Data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#requesting-execution-of-hotkeys)
```
ExHotkey(websocket,5675uj643,"")
```

# change current model
`mdch(websocket,modelid)`
This function loads a new model when called. Note that you need to get an ID first using [getmd](https://github.com/mlo40/VsPyYt/wiki#get-current-models-information) or [listvtsmodel](https://github.com/mlo40/VsPyYt/wiki#list-models)<br/>
how to use
```
await mdch(websocket,"a5a3mjka3ja3jj3jjj3")
```

# list and get data of all art meshes in model
`listArtM(websocket,modeldid)`<br/>
if you use this the console will print out data about all artmeshes in a loaded model
you can also do the code below to get specific data<br/>
data the function handels [page](https://github.com/DenchiSoft/VTubeStudio#requesting-list-of-artmeshes-in-current-model)<br/>
```
md = await listArtM(websocket,"modeldid")
meshnamenumber = md["data"]["numberOfArtMeshNames"]
meshtagnumber = md["data"]["numberOfArtMeshTags"]
artMeshNames = md["data"]["artMeshNames"]
artMeshTags = md["data"]["artMeshTags"]
print(meshnamenumber)
print(meshtagnumber)
print(artMeshNames)
print(artMeshTags)
```

# Asking user to select ArtMeshes
`AskMeshSelect(websocket,textOverride,helpOverride,requestedArtMeshCount,activeArtMeshes)`<br/>
The function shows pop up text.
Data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#asking-user-to-select-artmeshes)
```
AskMeshSelect(websocket,"This text is shown over the ArtMesh selection list.","This text is shown when the user presses the ? button.",5,"artmesh")
or
payload = [artmesh,armesh2]
AskMeshSelect(websocket,"This text is shown over the ArtMesh selection list.","This text is shown when the user presses the ? button.",5,payload)
```

# move model
`mdmv(websocket,time,revelance,xp,yp,rot,size)`<br/>
this function moves the currently loaded model<br/>
data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#moving-the-currently-loaded-vts-model)<br/>
```
await mdmv(websocket,0.2,False,0.1,0.1,300,-22.5)
```

# Load Item
`loaditem(websocket,fileName,X,Y,Size,Rotation,fadeTime0-2,order/layer,failIfOrderTaken,smoothing,censored,flipped,locked,unloadWhenPluginDisconnects)`<br/>
Data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#loading-item-into-the-scene)
```
await loaditem(websocket,"b_woozy (@denchisoft).png",0,0,0,0,0.5,4,0,False,False,False,False,True)
```

# Remove Item
`rmitem(websocket,unloadAllInScene,unloadAllLoadedByThisPlugin,allowUnloadingItemsLoadedByUserOrOtherPlugins,instanceIDs,fileNames)`<br/>
removes items from scene, can deleat multiple at once
Data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#removing-item-from-the-scene)
```
await rmitem(websocket,False,False,True,itemid,"b_woozy (@denchisoft).png")
or for multiple

payload1 = [itemid,itemid2]
payload2 = [itemname,item2name]
await rmitem(websocket,False,False,True,payload1,payload2)
```

# Control Item and Item Animation
`conitem(websocket,itemInstanceID,FPS,frame,brightness,ALPHA,setAutoStopFrames,autoStopFrames,setAnimationPlayState,animationPlayState)`<br/>
Data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#controling-items-and-item-animations)
```
conitem(websocket,itemid,12,3,1,1,True,[0, 7, 26],True,True)
```

# Move Item
`mvitem(websocket,itemarray)`<br/>
mv item passes on a array, due to this you can actually move multiple items at the same time.
Data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#moving-items-in-the-scene)
```
payload = [
    {
    "itemInstanceID": itemid,
    "timeInSeconds": 1,
    "fadeMode": "easeOut",
    "positionX": 0.2,
    "positionY": -0.8,
    "size": 0.6,
    "rotation": 180,
    "order": -1000,
    "setFlip": True,
    "flip": False,
    "userCanStop": True
    },
    {
	"itemInstanceID": item2id,
	"timeInSeconds": 0.5,
	"fadeMode": "zip",
	"positionX": 1,
	"positionY": 1,
	"size": 0.3,
	"rotation": 0,
	"order": 25,
	"setFlip": False,
	"flip": False,
	"userCanStop": False
	}
    ]
await mvitem(websocket,payload)
```

# change model color
`TintArtM(websocket,r,g,b,a,tintall,num,exactarray,conarray,tagexactarray,tagconarray)`<br/>
tintall is a bool that checks is you want to color all art meshes, if True all settings that aren't rgb and alpha can be left as "", if False you need to define those slots using mesh information you get from [listArtM](https://github.com/mlo40/VsPyYt/wiki#list-and-get-data-of-all-art-meshes-in-model)<br/>
data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#tint-artmeshes-with-color)
```
await TintArtM(websocket,255,150,0,255,True,"","","","","")
```