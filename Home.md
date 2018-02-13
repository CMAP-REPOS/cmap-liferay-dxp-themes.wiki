## Background

In Liferay, theme projects define the look and feel of both frontend and backend pages. For more information, see [Themes and Layout Templates](https://dev.liferay.com/es/develop/tutorials/-/knowledge_base/7-0/themes-and-layout-templates) in the Liferay documentation.

Across the various branches in GitHub, there are currently three theme projects.

* **cmap-2017-theme**

  This is the main theme for the public CMAP website.

* **cmap-onto-2050-theme**

  This is the theme for the ON TO 2050 plan website.

* **cmap-visualizations-theme**

  This is the theme for the [mobility data visualizations](http://www.cmap.illinois.gov/mobility/explore#/).

## Building

Themes can be built with either gulp or Gradle. To build with gulp, run the `gulp build` or `gulp watch` task in the theme’s root folder. To build with Gradle, run the build / build task in the Gradle Tasks pane of the IDE. 

## Deploying

Themes can be built with either gulp or Gradle. To build with gulp, run the `gulp deploy` task in the theme’s root folder. The theme’s WAR file will be deployed to the deployPath value specified in the theme’s liferay-theme.json file. To deploy with Gradle, run the build / deploy task in the Gradle Tasks pane of the IDE.

Example liferay-theme.json:

    {
      "LiferayTheme": {
        "deployPath": "/Workstate/Projects/CMAP/LiferayDeveloperStudio/liferay-workspace/bundles/deploy",
        "themeName": "cmap-2017-theme",
        "appServerPathTheme": "/Workstate/Projects/CMAP/LiferayDeveloperStudio/liferay-workspace/bundles/tomcat-8.0.32/webapps/cmap-2017-theme",
        "deployed": false,
        "appServerPath": "/Workstate/Projects/CMAP/LiferayDeveloperStudio/liferay-workspace/bundles/tomcat-8.0.32"
      }
    }

The Liferay IDE will write to the liferay-theme.json file, so don't be surprised if you get notifications in your IDE or text editor about it changing on disk.

## Building and Deploying in the IDE

In the Liferay IDE, you can add module resources to your local server to automatically build and deploy them any time you modify files in the src directory.

For more info, see [Deploying Modules with Liferay IDE](https://dev.liferay.com/es/develop/tutorials/-/knowledge_base/7-0/deploying-modules-with-liferay-ide) in the Liferay documentation.

## Deploying to the Server

Copy the theme's WAR file from the theme's `dist/build` directory to the `deploy` directory on the server. For both the dev and prod servers, the path is `/webapps/liferay-4p/liferay-dxp-digital-enterprise-7.0-sp4/deploy`.

Update permissions on the remote WAR file to make it writable -- 646 should work.

Watch the logs to make sure the theme has been successfully deployed. When the deployment is complete, you should see a line similar to this in the logs:

    17:36:29,050 INFO  [Refresh Thread: Equinox Container: a0e0c2f0-0a73-0017-15d1-964ebca560be][BundleStartStopLogger:35] STARTED cmap-2017-theme_1.0.0 [533]
