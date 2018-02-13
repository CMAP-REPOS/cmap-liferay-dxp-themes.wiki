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

## Building and Deploying in the IDE

In the Liferay IDE, you can add module resources to your local server to automatically build and deploy them.

For more info, see [Deploying Modules with Liferay IDE](https://dev.liferay.com/es/develop/tutorials/-/knowledge_base/7-0/deploying-modules-with-liferay-ide) in the Liferay documentation.

