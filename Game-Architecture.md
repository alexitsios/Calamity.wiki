This page is a work in progress.

# Introduction

**What is this?**

- The `Game Architecture` page is a technical document that provides details of how to use our systems, and the external systems we're using.

## Design Principles
- We aim for modular designer-friendly systems that allow for more opportunity for creative exploration throughout development and help us make a better game. 
- Our goal for our project assets are to be maintainable, flexible systems that allow for easy adoption of new designs.
- We make use of the modularity of Unity's component injection with ScriptableObjects.
  - Credit the ideas: https://youtu.be/raQ3iHhE_Kk , https://youtu.be/6vmRwLYWNRo
  - Each primitive data type is stored as a ScriptableObject.
  - References to assets are abstracted through ScriptableObjects to give them more practical use.
    - Examples are given in relevant areas of this documentation.

## Folders and Asset Structure
- Conform new systems to our existing folder structures whenever possible.
- Scripts should be kept with their relevant assets, not all in a single “Scripts” folder that will eventually grow large and unmanageable.
- No loose files. Everything should be organized into their proper project folders.
- Don't put every ScriptableObject in the same asset menu or folder when using [CreateAssetMenu()]. 
  - A ScriptableObject is a serializable class type, not a category of assets.
- Reference the [#MenuOrganization](#menus-and-code-organization) section for technical details.

# Audio System

## Unity Documentation

🎓 The Basics: https://learn.unity.com/tutorial/working-with-audio-components-2019-3

Official Documentation
- **tldr; We use `.ogg` audio files because Unity converts them anyway.**
- https://docs.unity3d.com/Manual/AudioOverview.html
- https://docs.unity3d.com/352/Documentation/Manual/AudioFiles.html

## Working with Audio Files in Calamity
### Adding New Audio Files
- Our AudioFiles are stored in ScriptableObject containers that expand the audio files properties and it gives us greater control over the sound.
- Export your audio files as `.ogg` extension.
- Rename the file to be something easily understandable from the title. 
  - Follow a standard naming convention like PascalCase, i.e. _Write the title as one group of text but capitalize each word._
  - Add a common suffix at the end of the title that describes at a glance how the audio is used, e.g. `Sfx` for sound effects or `Music` for music. 
  - A full example of a well named file would be renaming from `619320__asuperiorpotato__facility-hum-ambience-loopable.ogg` to `FacilityHumSfx.ogg`.
- After renaming the file, add it to the project by dragging it into its appropriate folder in our asset structure, or create folders under the Audio section as you need.
  - First load audio files into the `_TestEnvironment` folder under `Assets` in the project window if you're loading a large number of files or are unsure of how to immediately integrate them. 
  - Remove or delete anything in the Test Environment folder at no risk to the project. 
  - This enables you to do final adjustments to the audio files before committing them to the projects assets.
  - Select the audio file in the project window to adjust its base settings.

### AudioFileContainers
- To integrate the audio file into the game, create a new `AudioFileContainer` from the CreateAssetMenu.
  - Right click in the project folder window, select Create > Audio > AudioFileContainer.
  - Drag your audio file onto the Source (Audio Clip) section.
  - Set the `Clamp Volume` to somewhere around `1` to test the sound at a regular volume.
    - A large range for the Clamp values will have the sound play at a range of volumes in the game. 0 is mute.
    - Use the `Preview` button to test. Note: Use it sparingly, it's been finicky. To be safe press Play in Unity before previewing. Unity needs to compile.
- The file is now successfully setup to work with our system.

****How Audio is Used:****
- When should the audio be played and how?
  - Instead of being a fixed to a single use, we tie the `AudioFileContainer` to an `AudioEvent`.
  - An AudioEvent is a feedback response to something that happens in the game.
  - We pair the audio file to an event to say _that sound_ will play when _this_ happens through event listeners.

### AudioEvents
  - There's a placeholder `_TestAudioEvent` to start with and use for testing AudioFilesContainers.
  - Create new AudioEvents in the AudioEvents folder or the test folder from the CreateAssetMenu.
    - Right click in the project window Create > Audio > SimpleAudioEvent
    - Drag the `AudioFileContainer` into one of the AudioFiles slots in the Unity Inspector.
    - Set the `volume` and `pitch` ranges or other settings as needed.
  - Now the Audio Event is ready to be used by the Level Designers or Audio Level Designers.

### Mixers
- To open the Mixer panel in Unity go to Window > Audio > Audio mixer.
- We have a few Mixers as placeholders, they can be changed as needed. 
- Audio Designers should modify or add to the Mixers, add effects, adjust any audio settings as needed.
  - Consider a File and Mixer naming convention that's consistent between all involved parties. e.g. PascalCase and adding a title suffix like `Sfx`, etc. 

# Command System
- `Player Commands` are C# scripts that carry out a specific function then trigger callback events as needed.
- Each Command is stored as a ScriptableObject that triggers callback GameEvents that are easily modifiable in Unity.
- Commands can invoke a series of callback events at once.

### Creating New Commands
- An empty Command that has no functionality other than to trigger callback events and catalog the command is available from the CreateAssetMenu.
  - Add it to the Commands folder in the Assets folder. Add new paths as needed.
  - Right Click, select Create > Player Commands > `EmptyCommand` to create a new empty command.
  - Set it up with callbacks.

### GameEvent Callbacks
- Commands can trigger a group of callback events when invoked.
- Our callback events are stored as ScriptableObjects called GameEvents.

### FeedbackCommands
- `FeedbackCommands` are special callback commands designed to trigger additional commands after a PlayerCommand is invoked, e.g. play a sound, flash the screen, camera shake, etc.

### FeedbackCollections
- `FeedbackCollections` are groups of `FeedbackCommands` that can happen at once. e.g. Multiple sounds, multiple screen effects or UI changes, etc.
- _// Audio is the only feedback type currently implemented._
 
# GameEvents
- `GameEvents` are simple triggers that invoke a wide range of functionality in the game.
- Organize new GameEvents into relevant folders in the Game Events folder.
- Create new GameEvents from the CreateAssetMenu
  - Right Click in the Game Events folder from the project window, select Create > Events > GameEvent

# Test Environment
- The `Activate Launch Scene` button in the Unity Editor will toggle the `Play` button between the current open scene and the main game.
- Changes to the `TestEnvironment` scene, or the "_TestEnvironment" folder under the Assets folder, won't be uploaded in a pull request so changes are at no risk to the project.
- Use the `_TestEnvironment` folder to load external files into a safe area in the project before integrating them to the rest of the folder structure.
- Use the `TestEnvironment` Scene to test models, features, or anything experimental.

# Technical Details

## Packages
- Only add additional packages to the project if absolutely necessary. 
- Keep external dependencies to a minimum. 
- Consult the team before adding new packages!
- Ideally, external plugins should be in a package format and go in the `packages` folder, not in `assets` folder.
  - Related Unity Documentation
    - https://docs.unity3d.com/Manual/CustomPackages.html
    - https://docs.unity3d.com/Manual/ScriptCompilationAssemblyDefinitionFiles.html

### Imported Packages
* Ink
* Poly perfect
* TextMeshPro
* Toolbar extender

## Menus and Code Organization
### AssetMenuSortOrders
  - Our asset menu organization class is called `AssetMenuSortOrders`
    - They're preset file paths that keep new objects in order.
  - The order is alphabetized. You can find the correct order in your IDE by searching for all the references to the paths you're using.
    - // If anyone has ideas for a simple alphabetize algorithm for the menus, that sorts when the editor refreshes, please share!
  - In the script, set the file path with [CreateAssetMenu]    
    - Direct new command scripts to the following directory, add sub-directories as needed,
```c#
[CreateAssetMenu(menuName = AssetMenuSortOrders.CommandsPath + "Empty Command", fileName = "EmptyCommand", order = AssetMenuSortOrders.CommandsOrder + 2)]
```
- Check _AssetMenuSortOrders.cs_ for the list of existing menu paths.
 
### MenuItemSortOrders
  - MenuItemSortOrders are similar to _AssetMenuSortOrders_ but it has less organization functionality.
  - It's used for organizing new menus in Unity, e.g.
```c#
[MenuItem(MenuItemSortOrders.SceneSettings + Emoji.EmojiConstants.Recycle + "Refresh Scene List Menu", priority = 50)]
```
### Custom Namespaces
- One way to keep our code organized and modular is by using functional-based namespaces. This helps us to better manage dependencies and keep things streamlined.
- Namespaces can also help avoid naming conflicts with imported packages. 
- Our namespace prefix is `Calamity` followed by `FunctionalGroupTitle`, e.g.
```c#
using Calamity.AssetOrganization;

namespace Calamity.EventSystem
{
    // class
}
```
* Wrap classes in namespaces starting with the prefix followed by the related system. 
* Add new namespaces as needed. 
* Remove any unused namespaces. 
* Note any added namespaces in your pull request description.

Our custom namespaces _(so far)_:
```c#
// Add and use namespaces as you need.
using Calamity.AssetOrganization;
using Calamity.Audio;
using Calamity.CommandSystem;
using Calamity.EventSystem;
using Calamity.Math;
using Calamity.Primitives;
using Calamity.SceneManagement;

// external namespaces
using Seeker.StringMarkupEncapsulation;
using Seeker.Emojis;
using RoboRyanTron.Unite2017.Events;
using Ink;    // And it's sub-namespaces
```

## Math Formulas as ScriptableObjects
- Storing simple math formulas as ScriptableObjects enables us to arrange GameEvents based on these formulas.

## Primitives as ScriptableObjects
- Storing primitive data types such as int, float, vector3, and more as ScriptableObjects enables us abstract data from our classes into standalone components in Unity.

## Scene Management 
- Scenes are abstracted by functional-use, e.g. `Audio` or `MainMenuUI`.
- Scenes are added to the Scenes list menu item after refreshing from Scenes > Settings > Refresh Scene List Menu
- Scenes are organized into folders under Scene > Game Scenes > [game scene category] > `New Scene`

## Technical Gameplay Details
### Monsters Factory Module
* All monsters subscribe to this singleton and are created by it. Links directly to the monster prefab via FindAsset(). Instantiates new monsters to the scene by loading scriptable objects. 
* Scriptable Object Template script	
* Single Monster Prefab with mesh, animator and behavior script
* Folder for Scriptable monsters filled with all monsters in the game
* New monster features are added to the template with a default value so old objects still function. 
* Monster meshes will follow a naming convention and be kept in a monster mesh folder. The scriptable objects will target this same named mesh. This link will be generated by an editor script. A second editor script will check for mismatched naming conventions, SOs without meshes and vice versa. 
* A default animator will be fine for most monsters. 
* A default behavior script will be fine for most monsters | This script will include the monster’s stats, populated by the SO. 
 
### Inventory Controller
* All weapons subscribe to this singleton. 
* Scriptable Object Template script 	
* Single Weapon Prefab with mesh, animator and shooting script
* Folder for Scriptable weapons filled with all weapons in the game
* New weapon features are added to the template with a default value so old objects still function. 
* Weapon meshes will follow a naming convention and be kept in a weapon mesh folder. The scriptable objects will target this same named mesh. This link will be generated by an editor script. A second editor script will check for mismatched naming conventions, Sos without meshes and vice versa. 
* Depending on the weapons, we may need an animator per weapon. This can follow the same naming conventions and folder placement as weapon meshes. 
* A default shooting script will be fine for most if not all weapons. | This script will include the weapon’s stats, populated by the SO. 

### Camera Controller
* Automatically switching to cameras by room proxy. 
* Prefab for each camera area. A large hitbox with inspector sliders to adjust size, camera location and pitch/angle. 
* An editor script to run a check that all camera area's are touching. All walkable area must have exactly one camera hitbox. 

<!--
### Character Controller
### Stats
### Movement
Tank controls
### Hiding
### Shooting
### Inventory
-->

### Bestiary
* Bestiary definitions can live in the monster and weapon SOs. 
* Possibly use Ink or a similar function to manage large volumes of text data. 

### Level structure
* Level design is abstract
* Each level will need to be custom build
* Instead of a level creating script, we will need something to handle transitioning from one area to another. 
* When moving from room to room, 1 scene is preferable but repositioning the game's origin will be required to avoid float point issues. 
* Consideration for a polygon editor package within unity depending on design preferences