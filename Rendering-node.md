Rendering node it's any desktop environment that is running instance of `nexrender.renderer`. 
Theoretically it can be any machine, but practically it must be performant machine running [OS X](https://en.wikipedia.org/wiki/OS_X) or [Windows](https://en.wikipedia.org/wiki/Microsoft_Windows) operating systems.

Also this system must have [Adobe After Effects](http://www.adobe.com/products/aftereffects.html) installed. Current software was successfully tested on:

* Adobe After Effects CS 5.5 [OS X 10.14.2]
* Adobe After Effects CC (version 12.1.168) [OS X 10.11.2, Windows 10 64bit]
* Adobe After Effects CC 2015 (version 13.6.0) [OS X 10.11.2]
* Adobe After Effects CC 2018.3 [Windows 2012 Server R2 Datacenter]
* Adobe After Effects CC 2019 [OS X 10.14.2]

If you successfully (unsuccessfully) tested it on other versions, please let me know!

## Description
Rendering nodes are not static, they can be added/removed in any time. After laucning rendering node sends api request to find any (or particular) [**Project**](https://github.com/Inlife/nexrender/wiki/Project-model) to render.

Rendering nodes are not strictly limited to run single instance per machine, and so they can be launched in several threads (instances of node.js process). If machine that is running those tasks is powerful enough. Also rendering node can be launched on same machine, that runs an [api server](https://github.com/Inlife/nexrender/wiki/API-server). They can even be launched together using single terminal command.

## Prerequisites
1. Your machine must have [node.js](https://nodejs.org/en/) >= 4.0, and [npm](https://www.npmjs.com/) installed.
2. Your machine must have Adobe After Effects installed.
3. Your version of Adobe After Effects must match versions that are installed on other machines in your `nexrender` network
4. Your machine must have working HTTP/HTTPS connection to [api server](https://github.com/Inlife/nexrender/wiki/API-server).
5. Your machine must have enough hard drive space to store rendered content.

## Instructions
Create directory for your renderer:

```sh
mkdir ~/nexrender && cd ~/nexrender
```

Download and install latest version of `nexrender` globally:

```sh
npm install -g nexrender
```

Start `nexrender` rendering node:

```sh
nexrender --renderer --host=127.0.0.1:3000 --aerender="/Applications/Adobe After Effects CC 2015/aerender"
```

Also you may create `"templates"` folder, and put there AE projects/templates that will be requested from [project.template](https://github.com/Inlife/nexrender/wiki/Project-model#template). Folders `"temp"` and `"results"` will be created automatically.

## Details
parameters | alias  | description
:--|:-:|:--
`--renderer` | `-r` | Tells apllication that you want to start rendering node
`--host`     | `-h` | `host:port`, where [api server](https://github.com/Inlife/nexrender/wiki/API-server) is working
`--aerender` |      | Path to local **aerender** binary
`--mp`       |      | Use multi frame render
`--mem`      |      | `--mem="25 25"` Percents of memory

For last two options, look documentation on [Adobe's site](https://helpx.adobe.com/after-effects/using/automated-rendering-network-rendering.html).

## Your render network structure
![scheme](https://cloud.githubusercontent.com/assets/2182108/13123764/84efaf94-d5c6-11e5-9517-69f940bfadbc.png)
