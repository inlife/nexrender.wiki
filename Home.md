<p align="center">
  <img src="https://cloud.githubusercontent.com/assets/2182108/13123763/8215afc6-d5c6-11e5-8462-039165c84e2f.png" />
</p>

-------

Automate your After Effects project creation and rendering routine. 

>Create your own render network.

## Purpose
Create application, that can automatically create and render AE projects from templates, and managing rendering queue. It's can be useful for everyone out there, who have constant routine of creating big amount of very similar projects. 

## Features
- asset import
- creating project from template
- AE expressions support
- automated rendering
- multiple machines support
- persistent database storage
- api library

## Use cases:
- Create own render network (render farm)
- Easy way to queue up projects
- Automate creating similar projects with different assets

## Description
To explain in simple words, what this library does is, ill show you this simple algorithm:
 
1. You create your AE project in your After Effects application
2. You copy this project on machine that will be a [rendering node](https://github.com/Inlife/nexrender/wiki/Rendering-node).
3. Somewhere on this or on the other machine you launch a [API server](https://github.com/Inlife/nexrender/wiki/API-server)
3. You create new request for render via api or via rest called [**Project**](https://github.com/Inlife/nexrender/wiki/Project-model)
4. Project information got saved into api database
5. After a while [render node](https://github.com/Inlife/nexrender/wiki/Rendering-node) queries api server and gets a fresh project object
6. Rendering node downloads [assets](https://github.com/Inlife/nexrender/wiki/Project-model#asset) provided with project, copies AE project file, puts assets nearby and starts rendering process
6. Api client gets notified when rendering started
7. Rendering node finishes rendering and starts post rendering tasks (it may be upload on youtube, etc.)
8. Rendering node cleans up working directory and finishes project. Then it's trying to get new project, and so on.