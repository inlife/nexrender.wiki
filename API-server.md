API server it's any desktop/server environment that is running instance of `nexrender.server`. API server can be launched on any machine that have an internet connection and direct ip connection (if [rendering nodes](https://github.com/Inlife/nexrender/wiki/Rendering-node) are spread across the globe).

## Description
API server is an HTTP server based on [express.js](http://expressjs.com/) that handles incoming (`GET`, `POST`, `PUT`, `DELETE`) requests and responds with HTTP status codes (currently there are only 2 status codes: `200` and `400`). So basically it's REST API. All incoming and outgoing information is formatted as `application/json`. 

API server stores information in local database. Database represented as `json` file, by default called `db.json`, and stored in directory where `nexrener` api server was started. Database file created at first HTTP request. 

Users may create/access/modify [**Projects**](https://github.com/Inlife/nexrender/wiki/Project-model#template) via `nexrender.api`, or via JSON REST API on `nexrender.server`.

Also [rendering node](https://github.com/Inlife/nexrender/wiki/Rendering-node) can be launched on same machine, that runs an api server. They can even be launched together using single terminal command.

## Prerequisites
1. Almost any popular operating system: e.g. (Ubuntu, Windows, OS X, ...) is supported
2. Your machine must have direct ip (if render nodes are outside local network)
3. Your machine must have [node.js](https://nodejs.org/en/) >= 4.0, and [npm](https://www.npmjs.com/) installed.

## Instructions
Create directory for your api server:

```sh
mkdir ~/nexrender && cd ~/nexrender
```

Download and install latest version of `nexrender` globally:

```sh
npm install -g nexrender
```

Start `nexrender` api server:

```sh
nexrender --api-server --port=3000
```

## Details
parameters | alias  | description
:--|:-:|:--
`--api-server`| `-s` | Tells apllication that you want to start api server
`--port`     | `-p`  | Port to listen

## Your render network structure
![scheme](https://cloud.githubusercontent.com/assets/2182108/13123764/84efaf94-d5c6-11e5-9517-69f940bfadbc.png)