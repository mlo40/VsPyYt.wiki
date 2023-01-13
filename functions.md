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
+ [Change Current Model](https://github.com/mlo40/VsPyYt/wiki/functions#change-current-model)
+ [List all Current Model Art Mesh data](https://github.com/mlo40/VsPyYt/wiki/functions#list-and-get-data-of-all-art-meshes-in-model)
+ [Move Model](https://github.com/mlo40/VsPyYt/wiki/functions#move-model)
+ [Change Model Color](https://github.com/mlo40/VsPyYt/wiki/functions#change-model-color)

# get token and authenticate with token
`token(websocket) and authen(websocket,authtoken)`<br/>
The function returns a token when called.
Data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#authentication)<br/>
```
authtoken = await token(websocket)#gets token
authen(websocket,authtoken)#uses token to authenticate session
```

# get tracking parameters
`gettrackparam(websocket)`<br/>
I have not used this parameter, so I do not have an example.
Data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#requesting-list-of-available-tracking-parameters)<br/>

# get current models information
`getmd(websocket)`<br/>
You can use the code below to get specific data about the model.
Data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#getting-the-currently-loaded-model)<br/>
```
model1 = await getmd(websocket)
model1id = model1["data"]["modelID"]#note this can also be used in the other fuctions  
print(model1id)
```

# get statistics of vtube studio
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

# move model
`mdmv(websocket,time,revelance,xp,yp,rot,size)`<br/>
this function moves the currently loaded model<br/>
data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#moving-the-currently-loaded-vts-model)<br/>
```
await mdmv(websocket,0.2,False,0.1,0.1,300,-22.5)
```

# change model color
`TintArtM(websocket,r,g,b,a,tintall,num,exactarray,conarray,tagexactarray,tagconarray)`<br/>
tintall is a bool that checks is you want to color all art meshes, if True all settings that aren't rgb and alpha can be left as "", if False you need to define those slots using mesh information you get from [listArtM](https://github.com/mlo40/VsPyYt/wiki#list-and-get-data-of-all-art-meshes-in-model)<br/>
data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#tint-artmeshes-with-color)
```
await TintArtM(websocket,255,150,0,255,True,"","","","","")
```