Welcome to the VsPyYt wiki!<br/>

quick msg never remove or change websocket in the functions

# get current models information
`getmd(websocket)`<br/>
if you use this the console will print out all information about the loaded model
you can also do the code below to get specific data<br/>
data the function handels [page](https://github.com/DenchiSoft/VTubeStudio#getting-the-currently-loaded-model)<br/>
```
model1 = await getmd(websocket)
model1id = model1["data"]["modelID"]#note this can also be used in the other fuctions  
print(model1id)
```

# get state of vtube studio
`getstate(websocket)`<br/>
if you use this the console will print out all information about vtube studio
you can also do the code below to get specific data<br/>
data the function handels [page](https://github.com/DenchiSoft/VTubeStudio#getting-current-vts-statistics)<br/>
```
stat = await getstate(websocket)
statistic = stat["data"]["uptime"]
print(statistic)
```

# get vtube studio directory's
`getvtsfolder(websocket)`<br/>
if you use this the console will print out all information about thhe vtube studio directory
you can also do the code below to get specific data<br/>
data the function handles [page](https://github.com/DenchiSoft/VTubeStudio#getting-list-of-vts-folders)<br/>
```
stat = await getstate(websocket)
bg = stat["data"]["backgrounds"]
items = stat["data"]["items"]
models = stat["data"]["models"]
print(bg)
print(items)
print(models)
```

# list models
`listvtsmodel(websocket)`<br/>
if you use this the console will print out data about all models loaded in vtube studio
you can also do the code below to get specific data<br/>
data the function handels [page](https://github.com/DenchiSoft/VTubeStudio#getting-a-list-of-available-vts-models)<br/>
```
md = await listvtsmodel(websocket)
statistic = md["data"]["numberOfModels"]
mdnames = md["data"]["availableModels"]["modelName"]
mdids = md["data"]["availableModels"]["modelID"]
print(statistic)
print(mdnames)
print(mdids)
```

# change current model
`mdch(websocket,modelid)`
this function loads a new model when called note you need to get a id first using [getmd](https://github.com/mlo40/VsPyYt/wiki#get-current-models-information) or [listvtsmodel](https://github.com/mlo40/VsPyYt/wiki#list-models)<br/>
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
md = await listArtM(websocket,modeldid)
meshnamenumber = md["data"]["numberOfArtMeshNames"]
meshtagnumber = md["data"]["numberOfArtMeshTags"]
artMeshNames = md["data"]["artMeshNames"]
artMeshTags = md["data"]["= md["data"]["artMeshNames"]"]
print(meshnamenumber )
print(meshtagnumber )
print(artMeshNames )
print(artMeshTags )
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