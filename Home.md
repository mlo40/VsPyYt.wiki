Welcome to the VsPyYt wiki!<br/>

quick msg never remove or change websocket in the functions

# get current models information
`getmd(websocket)`<br/>
if you use this the console will print out all information about the loaded model
you can also do the code below to get specific data<br/>
```
model1 = getmd(websocket)
model1id = model1["data"]["modelID"]#note this can also be used in the other fuctions  
print(model1id)
```

# get state of vtube studio
`getstate(websocket)`<br/>
if you use this the console will print out all information about vtube studio
you can also do the code below to get specific data<br/>
```
stat = getstate(websocket)
statistic = stat["data"]["uptime"]
print(statistic)
```

# get vtube studio directorys
`getvtsfolder(websocket)`<br/>
if you use this the console will print out all information about thhe vtube studio directory
you can also do the code below to get specific data<br/>
```
stat = getstate(websocket)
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
data thefunction sends and recives [page](https://github.com/DenchiSoft/VTubeStudio#getting-a-list-of-available-vts-models)<br/>
```
md = listvtsmodel(websocket)
statistic = md["data"]["numberOfModels"]
mdnames = md["data"]["availableModels"]["modelName"]
mdids = md["data"]["availableModels"]["modelID"]
availableModels
print(statistic)
print(mdnames)
print(mdids)
```

# change current model
`mdch(websocket,mdid)`

# list and get data of all art meshes in model
`listArtM(websocket,mdid)`

# move model
`mdmv(websocket,time,revelance,xp,yp,rot,size)`

# change model color
`TintArtM(websocket,r,g,b,a,tintall,num,exactarray,conarray,tagexactarray,tagconarray)`
