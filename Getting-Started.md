# Getting Started with Typewriter

## Installing the Plugin

To install the Typewriter plugin on your spigot Minecraft server, follow these steps:

1. Download the plugin from [here](#download-link).
2. Place the downloaded .jar file in your server's `plugins` folder.
3. Restart your server to complete the installation.

### Basic Adapter
The basic adapter contains the base entries for any server.

To install the basic adapter (or any for that matter), follow these steps:

1. Download the `BasicAdapter.jar` file from [here](#adapter-download-link).
2. Place it in the `server/plugins/Typewriter/adapters` folder.
3. Restart your server to complete the installation.

#### Pre-Made Adapters

In addition to the basic adapter, Typewriter also offers several pre-made adapters that can be easily installed and configured. For a list of available adapters and instructions on how to install them, see [here](#adapters-link).


# Installing the Visual Interface

The visual interface for Typewriter allows you to easily configure and manage your player interactions without the need for complex coding. To install the visual interface, follow these steps:

1. Download the application from [here](#download-link).
2. Install the application on your computer.
3. Open the application.
4. In the application, click on the "Open Typewriter Directory" and navigate to your local plugin folder of typewriter. `.../server/plugins/Typewriter`
5. Click "Choose" to let Typewriter work in that directory.


<img src="assets/getting-started/typewriter-open-directory.png" width="400">


Once opened, you can use the visual interface to create and configure quests, NPC dialogues, and more. The interface also allows you to view and edit your server's existing player interactions.

## First interaction
Let's create our first interaction. Our example interaction will look like this:

1. The player clicks on a flower.
2. A chat dialogue is opened and the player is given three options.
   - Looking at the flower
   - Smelling the flower
   - And touching the flower
3. All options lead to some dialogue. But some behavoir changes depending on the option.
   - Looking at the flower will have different dialogue the second time.
   - Smelling the flower will have simple dialogue.
   - Touching the flower will give the player a flower one time.


  