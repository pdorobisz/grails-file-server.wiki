## Description
This plugin provides controller that allows you to serve files from any directory on disk. You can specify multiple "root" directories which contain files that should be served. In request you have to specify root directory you want to get file from and path to file (relative to root).

## Configuration
Add plugin to _grails-app/conf/BuildConfig.groovy_:

    grails.project.dependency.resolution = {
        ...
        plugins {
            ...
            runtime ':file-server:0.2.1'
        }
    }

Add _download_ controller provided by this plugin to _grails-app/conf/UrlMappings.groovy_:

    class UrlMappings {
        static mappings = {
            "/download/$root/$path**"(controller: "file")
        }
    }

Add all directories you want to serve files from to _grails-app/conf/Config.groovy_:

    grails.plugins.fileserver.paths=[
        "root1": "/path/to/dir1",
        "root2": "/path/to/dir2"
    ]

To enable logging for plugin's controller add following to _grails-app/conf/Config.groovy_:

    log4j = {
        ...
        debug 'grails.app.controllers.org.grails.plugins.fileserver'
    }

## Usage
Specify in URL root directory you want to download file from and path to file (relative to root directory):  
`<APP_URL>/download/rootName/pathToFile/file`  
For example `<APP_URL>/download/root1/dirA/dirB/somefile.txt` refers to (according to configuration given in above example) `/path/to/dir1/dirA/dirB/somefile.txt`.  
When file cannot be found or there is no root directory with name specified in URL controller will return error code 404.