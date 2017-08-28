# Getting Started - How to create a plugin?

## Step 1 - Install prerequisites

In order to get setup to build the Stingray getting started plugin you'll need [a Git client](https://git-scm.com/) to clone the content of this repository on your computer.

If you want your plug-in to include C/C++ libraries that extend the editor or the engine, you will also need:

-   [Ruby 2.0 or later](http://rubyinstaller.org).

-   [Node 6.11.2 LTS or later](https://nodejs.org/en/).

-   [Visual Studio 2015 with Update 3 & Patch KB3165756](https://www.visualstudio.com/downloads/#visual-studio-professional-2015-with-update-3).

## Step 2 - Get a developer build of Stingray 1.9

You can find an official build of Stingray v1.9.1469 at the following location <https://autodesk.box.com/shared/static/iaeqrqzs625fy9thmxk7mrwulck2cc9o.zip>

You can also grab a smaller developer build that doesn't include CLIC and all mobile platform engines. This build is ideal if you wish to do everything on PC for PC. Otherwise you should grab the official build above.

[Stingray v1.9.1469 Developer Build](https://autodesk.box.com/shared/static/bd1r595vofq734pvkzocsc3u7uf09wg3.zip)

If you want to build your own version of Stingray you can follow the instructions on the README page at <https://git.autodesk.com/gameware/stingray/tree/1.9.1494.0>.

## Step 3 - Clone the Stingray Plugin repo

Ready to change the world!?

Clone the plugin repo at <https://github.com/AutodeskGames/stingray-plugin>

> git clone https://github.com/AutodeskGames/stingray-plugin.git MY_PLUGIN_NAME

**Change `MY_PLUGIN_NAME` for something more interesting, like `forge-plugin`.**

Once you have clone your plugin repo into a folder, go into that folder.

> cd MY_PLUGIN_NAME

When you are in the plugin repo folder, you should be able to make a first build by running:

> ruby make.rb

You can now start your Stingray Editor build and install the plugin at `./plugin/example.stingray_plugin` using the Plugin Manager. For more information please see <http://help.autodesk.com/view/Stingray/ENU/?guid=__stingray_help_plugins_add_remove_plugins_html>.

## Step 4 - Start hacking!

At this stage, you probably want to rename a few things in the plugin descriptor to give a personality to your plugin. I suggest you look at [how to create a cool plugin demo](https://github.com/AutodeskGames/stingray-plugin/wiki/How-to-create-a-cool-plugin) for how this can be done or how to define a plugin descriptor at <http://help.autodesk.com/view/Stingray/ENU/?guid=__sdk_help_define_a_plugin_html>.

Then I suggest you create a GitHub repo somewhere and push what you've done so far.

First let's rename the stingray-plugin `origin` to `upstream`.

> git remote rename origin upstream

Now add the remote url of your new origin, i.e.

> git remote add origin https://github.com/jschmidt42/giphy-plugin.git

**Replace `https://github.com/jschmidt42/giphy-plugin.git` with your repo url.**

And finally push what you have so far:

> git push -u origin master

Once you renamed a few things, let your creativity and fingers guide your through a wonderful and exciting experience...

*Have fun! That is the most important!*

# Technology Overview

Stingray is an interactive engine (and an editor) allowing a user to author games or interactive applications (VR or otherwise). The Stingray Editor supports a flexible plugin API allowing a user to enhance the capability of the editor.

## Documentation resources

- [Stingray SDK](http://help.autodesk.com/view/Stingray/ENU/?guid=__sdk_help_introduction_html)
- [Ways to extend stingray](http://help.autodesk.com/view/Stingray/ENU/?guid=__sdk_help_extensibility_options_html)
- [Format of the Stingray plugin descriptor](http://help.autodesk.com/view/Stingray/ENU/?guid=__sdk_help_define_a_plugin_html)

### Extending the Editor
  - [Writing an Editor plugin](http://help.autodesk.com/view/Stingray/ENU/?guid=__sdk_help_extend_editor_html)
  - [Development tips when using the editor javascript API](http://help.autodesk.com/view/Stingray/ENU/?guid=__sdk_help_extend_editor_plugin_development_tips_html)

### Extending the Engine
  - [Writing a plugin for the engine](http://help.autodesk.com/view/Stingray/ENU/?guid=__sdk_help_extend_engine_html)
  - [Defining a custom Flow Node](http://help.autodesk.com/view/Stingray/ENU/?guid=__sdk_help_custom_flow_nodes_html)

### Lua Development 
- Official [Stingray Lua documentation](http://help.autodesk.com/view/Stingray/ENU/?guid=__lua_ref_index_html)
- For developping and debugging Lua code (both engine and editor) we suggest you use [Visual Code](https://code.visualstudio.com/) with the [Stingray Debugger](https://marketplace.visualstudio.com/items?itemName=jschmidt42.stingray-debug) extension.
- Nice Lua [Cheat sheet](https://github.com/lochrist/DocHoliday/blob/master/lua_cheatsheet.md).

## Plugins ideas

| Idea             | Difficulty | Description |
|:-----------------|:-----------:|:------------|
| Forge API        | Easy | Wrap the Forge web API into some C and Lua API for Stingray |
| Load Maya Scene  | Hard | Create a plugin using the OpenMaya API libs to parse and load Maya scene files on the fly. |
| FMOD integration | Easy | Create an Stingray plugin API wrapper for the FMOD sound library |

## Sample Applications

Here are a list of already existing plugins and examples that can be used either as tutorials on how to implement some specific workflows or as inspiration.

### Plugin installation

Here are the instruction to install any of the plugins described below:

1- Open Stingray Plugin Manager

![pm](img/plugin-manager-menu.png)

2- Press Add Plugin and navigate to the `stingray-plugin-api-samples/samples` folder and select the `.stingray_project` in one of the plugin folder:

![pm](img/plugin-manager.png)

![pm](img/select-plugin-descriptor.png)

3- See what has been added to Stingray :) Usually, it will be a new menu item in the `Window` menu or a totally new menu in the Main menu toolbar.

![pm](img/thunderstorm-installed.png)

### Giphy

The giphy plugin is a fun plugin that adds to the editor a views to download giphy images from the data giphy web service and allow the user to import them into a project to play them back at runtime on a nice unit resembling to a TV.

![image](https://user-images.githubusercontent.com/4054655/29778316-f3064f24-8bdc-11e7-87b8-781d854b8f23.png)

![image](https://user-images.githubusercontent.com/4054655/29778480-88ae599a-8bdd-11e7-97d1-73e4dc86a7a8.png)

![image](https://user-images.githubusercontent.com/4054655/29778364-1fdf54be-8bdd-11e7-99ba-e8b15f053927.png)

Here's the tutorial to create that plugin yourself <https://github.com/AutodeskGames/stingray-plugin/wiki/How-to-create-a-cool-plugin>.

You can also take a peek at this GitHub repo that did the job for you to assemble everything.

<https://github.com/jschmidt42/giphy-plugin>

#### Topics covered by the plugin
- How to create a new editor [tool panel](http://help.autodesk.com/view/Stingray/ENU/?guid=__sdk_help_extend_editor_plugin_extensions_views_and_dialogs_html)
- How to fetch data from a remote server
- How to create an [engine plugin](http://help.autodesk.com/view/Stingray/ENU/?guid=__sdk_help_extend_engine_html)
- Setup a custom material to display on a unit
- How to integrate STB to read an image
- RenderMeshAPI


### HTML5

Render HTML5 views in Stingray. The engine plugin uses [CEF](https://bitbucket.org/chromiumembedded/cef) to render HTML5 content to texture buffers. Once the texture buffers are generated, the render resource is assigned to the view's material `html5_texture` slot.

<https://github.com/jschmidt42/stingray-html5>

![image](https://cloud.githubusercontent.com/assets/4054655/23341516/1062bbda-fc17-11e6-807f-11dd64628d52.png)

![image](https://cloud.githubusercontent.com/assets/4054655/23341454/023683da-fc16-11e6-9785-f7e64f8d0682.png)

![image](https://cloud.githubusercontent.com/assets/4054655/23341459/144ed0c2-fc16-11e6-8707-c3857a3e4644.png)

#### Topics covered by the plugin
- How to create an [engine plugin](http://help.autodesk.com/view/Stingray/ENU/?guid=__sdk_help_extend_engine_html)
- CEF integration in the engine
- RenderMeshAPI

## Singray Plugin API Samples

This [repository](https://github.com/AutodeskGames/stingray-plugin-api-samples) contains a lot of different plugin examples covering most of the extensions systems of Stingray. Here are a few notable examples part of this repository:

### [Viewport extension plugin](https://github.com/AutodeskGames/stingray-plugin-api-samples/tree/master/samples/viewport_extension)

This example showcases how to create an editor tool with an embedded viewport. You can code all the viewport interaction using the Lua API.

![vp](img/viewport-extension.png)

See the [viewport extension](http://help.autodesk.com/view/Stingray/ENU/?guid=__sdk_help_extend_editor_plugin_extensions_viewports_html) documentation for more information.

### [Mesh Import plugin](https://github.com/AutodeskGames/stingray-plugin-api-samples/tree/master/samples/mesh_import)

This example shows how to create a custom Stingray Importer. You will be able to add a new file extension support. This example adds support for `.obj` file.

![obj](img/obj-importer-selection.png)

You can even provide a custom viewing and acceptance dialog:

![obj](img/obj-importer-dialog.png)

And then the importer generates new stingray assets (unit and material):

![obj](img/demon-bomb-asset.png)


#### Topics covered by the plugin
- [Importer extension](http://help.autodesk.com/view/Stingray/ENU/?guid=__sdk_help_extend_editor_plugin_extensions_imports_html)
- Understanding the [action](http://help.autodesk.com/view/Stingray/ENU/?guid=__sdk_help_extend_editor_plugin_extensions_actions_html) system will help creating custom importer workflow as well.
- How to create a new dialog [tool panel](http://help.autodesk.com/view/Stingray/ENU/?guid=__sdk_help_extend_editor_plugin_extensions_views_and_dialogs_html)


### Mithril components
This is a [plugin](https://github.com/AutodeskGames/stingray-plugin-api-samples/tree/master/samples/mithril_components) containing multiple UI example. All these examples uses the [Mithril](https://mithril.js.org/) web framework. All examples are available through the Developers Menu:

![mithril menu](img/mithril-components-menu.png)

  - `layout` shows how to place ui on screen:
  
    ![layout](img/layout.gif)

    More documentation on layout can be found [here](http://help-staging-beta.autodesk.com/view/Stingray/ENU/?guid=__interactive_help_sdk_help_extend_editor_mihtril_layouts_html).

  - `list-view` :

    ![list](img/list-view.png)

  - `tree-view`:

    ![tree](img/tree-view.png)


### Thunderstorm

This [plugin](https://git.autodesk.com/phaneus/stingray-thunderstorm) shows how to connect using a web socket API to the Autodesk Thunderstorm service which can be used to execute scripts that will generate arbitray shapes. The plugin will create a new stingray unit out of those shapes and you will be able to use those shapes in Stingray level.

#### Topics covered by the plugin
- Property editor (see official [documentation](http://help.autodesk.com/view/Stingray/ENU/?guid=__sdk_help_extend_editor_property_editor_usage_html))
- Websocket communication
- Exporting a `.unit` and `.material` and `.bsi`
- Triggering compilation

### Flow graph

This [plugin](https://git.autodesk.com/grenies/stingray-flow-sample) showcases how to create a new Flow node (using the engine SDK) and make this node available to the Flow Editor.

- The engine flow node code is located in the folder `engine`.
- Everything you need to setup in the editor is in the folder `plugin`.
- You will need to run `ruby make.rb` at the root of the plugin to build and package everything.

![flow](https://raw.git.autodesk.com/grenies/stingray-flow-sample/master/img/graph_example.png?token=AAACY6fpBGOrTI42-WNL6HDK2-DdSeanks5ZrYlywA%3D%3D)

#### Topics covered by the plugin
- Creating a runtime [flow node](http://help.autodesk.com/view/Stingray/ENU/?guid=__sdk_help_custom_flow_nodes_html)
- Adding flow definition to make the node is available in the editor.