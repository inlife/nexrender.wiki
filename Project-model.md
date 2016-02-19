# Project model
Project model is used to store data about AE template (project). 

This data is enough to create new rendering job, send it to api server. And then, after data is saved, one of rendering nodes will take this object and will start rendering process. After rendering is done - rendering node will update information about this project on the api server. If client api was listening for project changes all that time - it will fire a callback as soon as rendering will finish or an error will be encountered.

## Example:
```js
/* Common project model might look like this: */
{
    template: 'template1.aepx',
    composition: 'composition1',
    type: 'custom',
    settings: {
        outputModule: 'h264',
        startFrame: 0,
        endFrame: 542
    },
    assets: [
        {
            type: 'project',
            src: 'http://example.com/projects/proj1.aepx',
            name: 'template10.aepx'
        }, {
            type: 'image',
            src: 'http://example.com/images/image1.jpg',
            name: 'tumb1.jpg'
        }, {
            type: 'image',
            src: 'http://example.com/images/image2.jpg',
            name: 'background.jpg',
            filters: [{
                name: 'cover',
                params: [1920, 1080]
            }],
        }, {
            type: 'audio',
            src: 'http://example.com/music/fligh_high.mp3',
            name: 'track.mp3'
        }, {
            type: 'script',
            src: 'http://example.com/projects/script.js',
            patch: '/var/www/example.com/projects/', 
            name: 'script.js'
        }
    ]
}
```
# Description:
## project
### template
|type|optional|
|:-:|:-:|
|string|false|

Template field is name of the [template (project)](https://helpx.adobe.com/after-effects/using/projects.html) file that will be used to render video from.<br>
**Note**: I suggest you not to use spaces in the name. 

*Examples: (template1.aepx, proj1.aepx)*

### composition
|type|optional|
|:-:|:-:|
|string|false|
Composition field is name of [composition](https://helpx.adobe.com/after-effects/using/composition-basics.html) in the template (*project*) file that will be used to render video from. <br>
**Note:** this field must be exactly the same as AE project's composition name. I suggest you not to use spaces in the name. 

*Examples: (comp1, "newComp")*

### type
|type|optional|
|:-:|:-:|
|string|true|

Type field is project type. It represents how project file will be handled while initializing renderer ([setup task](https://github.com/Inlife/nexrender/blob/master/renderer/tasks/setup.js)). All project types are listed below:

* default - Renderer will try to copy project template from "templates" dir.
* custom - Renderer will skip copiying, and will try to download project from assets. 

**Note:** If project's type is set to "custom" and asset with type "project" will not be found - an error will be triggered.

### settings
|type|optional|
|:-:|:-:|
|object|true|

Settings represent options that will be passed direclty to **aerender** process on startup of [render task](https://github.com/Inlife/nexrender/blob/master/renderer/tasks/render.js).

### settings.outputModule
|type|optional|
|:-:|:-:|
|string|true|
OutputModule field describes the name of [output module template](https://helpx.adobe.com/after-effects/using/basics-rendering-exporting.html) that will be used to render current project. You can define your own output templates as described in link above. 

**Note:** default value is: "h264". I suggest you to check your AE configuration, to verify that you have that output module, and if not - you must create one.

### settings.startFrame
|type|optional|
|:-:|:-:|
|number|true|
StartFrame is field that tells **aerender** which frame should be first in composition. The previous frames will be skipped.

### settings.endFrame
StartFrame is field that tells **aerender** which frame should be first in composition. The rest frames will be skipped. 

**Note:** If you tell **aerender** to render more frames then the amount that is defined in AE project - it will, no errors will be occured. Video will be longer, and will include all the content that was long enough.

### assets
|type|optional|
|:-:|:-:|
|array|true|

Assets field is an array of [**asset**](#asset) objects.

## asset
|type|optional|
|:-:|:-:|
|object|true|
Asset represents an entity that describes file, which will be downloaded into project working directory.

### asset.type
|type|optional|
|:-:|:-:|
|string|false|
Asset type is string that defines how this asset will be treated. List of available types:

* project - If [project.type](#type) is set to "custom" this asset type is obligatorily needs to be defined. In other case error will be raised
* image - Using this type you are able to call [filter](#filters) methods for image processing.
* audio - Currently there are no defined conditions assiciated with this value
* script - This type describes type of files that will be treated as js [expressions](https://helpx.adobe.com/after-effects/using/expression-basics.html) for projects. They require an [asset.patch](#assetpatch) field to be defined.
* data - This type is equal to "script".
* "any-name" - There are no strict limits for asset types, so valid type can be any string

### asset.src 
|type|optional|
|:-:|:-:|
|string|false|
Asset src is url that points on the asset resource which is described in current asset entity. Asset will be downloaded straight outta that "src", and will be put next to template (project) file. See [download task](https://github.com/Inlife/nexrender/blob/master/renderer/tasks/download.js).

### asset.name
|type|optional|
|:-:|:-:|
|string|false|
Asset name is field that describes under which name asset will be stored after download is complete. Used to rename asset to name that was set in AE template (project) file. For details see [rename task](https://github.com/Inlife/nexrender/blob/master/renderer/tasks/rename.js)

**Note:** This process can be called **asset substitution**. One of basic concepts for AE project automation.

### asset.patch
|type|optional|
|:-:|:-:|
|string| [asset.type](#assettype) is set to 'script' or 'data' then `true`|
Asset patch is string that stores absolute path to asset. **Absolute path on machine, where template was created**. It will be used in [patch-task](https://github.com/Inlife/nexrender/blob/master/renderer/tasks/patch.js) to rewrite absolute path to new path (path on the machine that will start **aerender**), that points to current project working directory. For this task AE template (project) **must be saved as template (.aepx)** and have **xml** header inside.

**Note:** This task may not work with other versions of AE (older, newer). But anyways, its one of basic concepts for AE project automation too.

### asset.filters
|type|optional|
|:-:|:-:|
|array|true|
Filters is array of [**filter**](#filter) objects.

## filter
|type|optional|
|:-:|:-:|
|object|true|
Filter is entity that describes how image asset will be treated, and which methods of [image processing library](https://github.com/oliver-moran/jimp) will apllied to this image asset.
See [filter task](https://github.com/Inlife/nexrender/blob/master/renderer/tasks/filter.js) for details.

### filter.name
|type|optional|
|:-:|:-:|
|string|false|
Filter name is the name of method which will be called for this image. 

### filter.params
|type|optional|
|:-:|:-:|
|array|true|
Array of plain params that will be passed as arguments to selected [method](#filtername).

**Note:** List of all possible methods and arguments can be found here: [oliver-moran/jimp](https://github.com/oliver-moran/jimp).