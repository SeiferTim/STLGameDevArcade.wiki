Welcome to the STLGameDevArcade wiki!

# About

This is a brand-new project that has only just gotten started. More information and details will be worked out shortly.

# Goals

The main goal is to build an application which will contain a 'Library' of small, individual games (made by members of the community). The master application will display a list of these games, allow the user to setup configurations (screen resolution, button/key configurations, etc), and launch individual games, which will read from the configuration to know how to run. When the player is done, they can exit the game to return to the master application. In addition, the individual games will all be able to access features that are integrated into the master application - hi-score tables, for example.

The master application (and each of the individual games) should be able to be run on as many machines as possible: windows, mac, linux, etc, by having multiple versions available that can be used per installation.


# Contribution

Everyone is invited to participate and contribute to the project, but the main focus will be on the STL Game Dev Co-op community. For now, all contributions will need to be authorized by [Tim Hely](https://github.com/SeiferTim), although it is planned to create a team of contributors to be in charge of things over time.

# Games

Each game can be made in whatever the creator wants to make it in: Game Maker, HaxeFixel, Unity, whatever, but must adhere to some guidelines:

Each game MUST read from a master config file when launched. This file is created by the master application, and will contain things like: Screen Resolution, control method (gamepad/keyboard), and possibly more.

Each game MUST utilize a simple gamepad control scheme using: Dpad/Analog Stick, Start Button, Select Button, A, B, X, and Y buttons. The game must be able to handle these inputs from both an actual gamepad, or a keyboard. They button/key mappings will be in the master config file. For example, someone might install the Arcade and not have a gamepad, so, in the master application they map WASD to be UP/LEFT/DOWN/RIGHT, and they map JKNM to be the 4 buttons. When they launch a game, the config file will say that they are using a Keyboard, and what the mappings are. Then the game will need to treat the keyboard buttons correctly.

Each game must be open source, and in it's own GitHub repository.

# Structure

This is a very tentative idea for the structure of this project.

* Master Install Script - this will be what someone will run to install the Arcade on a computer. It will take the source fo the master application, build it for the target computer, and grab all of the individual games. 
* Master Application Source - this will be where the master application's source code is stored. The current plan is to build this in HaxeFlixel.
* Library - the games library will be composed of individual library files which will contain the URL to the repository for each game, the name of the game, and other important details about the game. When the master install script is run, it will use these files to grab the compiled version of each game based on the target (windows, mac, etc).