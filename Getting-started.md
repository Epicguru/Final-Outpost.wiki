Final Outpost is an open source community driven game that encourages modding and community created content.
Wheather you want to create a plugin (a mod), contribute to the official game, or just browse the source for this project, there is one starting point.

### Cloning the repository
Cloning this repository is quite easy. Using git command line, clone this repository into a new workspace, since it contains various gradle sub-projects. If git command line is not your thing, or you have not really used git extensively before, I highly recomend using [Git Kraken](https://www.gitkraken.com). Either way, you should clone the official repository in order to begin development.

### IDE
In order to develop plugins or official content you will need an IDE. I always develop using [Eclipse (Neon)](http://www.eclipse.org/downloads/eclipse-packages/?osType=win32&release=undefined) using Buildship for Gradle integration. Other IDEs such as [IDEA](https://www.jetbrains.com/idea/) and [Netbeans](https://netbeans.org) should also work, but are untested. Above all your IDE should have a solid gradle integration as Gradle manages everything from external dependencies to plugin management. Using your IDE of choice import the root project (normally called Game) **as a gradle project**. If only one project shows up when you import it, you have not imported it as a gradle project. If you are using Eclipse, ensure that you have [Buildship](https://projects.eclipse.org/projects/tools.buildship) installed in eclipse. Follow the link for more info on how to install Buildship integration.

## Plugins
Plugins form a core part of Final Outpost. They are what run the game, using the Engine. Final Outpost's engine simply contains plugin loading methods, as well as helper classes and a high level API. In fact, everything that you see in the 'vanilla' game is actually created by a plugin - the _core_ plugin. Plugins are made to be easily distributable and independent, compressing down (including content) into a single zip file.
### Creating a plugin
Chances are you want to create content for the game. This must be done using a plugin, so the first step is to create one. 

To start you will have had to cloned the repository into your preferred IDE - mine is eclipse - and refreshed the gradle dependencies. There should be no errors in the program assuming that you cloned the _master_ branch. If there are any, try refreshing the gradle dependencies. You should see _at least_ 4 gradle projects: 
- **Game**          - The container project that bundles all other projects together. Never changes.
- **Engine**        - The, duh, game engine that runs all plugins and contains the games' high level API. Never modifiable by plugins, only interaction.
- **FinalOutpost**  - The plugin that adds all official _vanilla_ content to the game. Also known as the _core_ plugin. Not modifiable by plugins.
- **ExamplePlugin (optional)** - An example plugin that does nothing and simply serves as a template or a reference for newcomers (that's you!). Not modifiable by plugins.
- **PluginTool (Optional)** - May not show up immediately, but is contained within the root folder (normally Game) and is a very useful tool for plugin developers. You might have to explicitly import this project. The executable jar file for this tool can be found within the Game project. This is not modifiable by plugins.
- **Launcher (optional)** - The launcher project that is used by users. Updates the game and the launcher itself. This is not modifiable by plugins.


