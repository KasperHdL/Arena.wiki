###Main
Main class initiates states

###GamePlayState
Sets up gameplay state.

###MainMenuState
Sets up main menu state.

###ShopKeeperState
Sets up shop menu state

###CollisionUtility
Handles collision detection

###VectorUtility
Handles vector calculations

###Assets
Assets class loads assets.

###Camera
Camera class controls position of view.

###EntityHandler
EntityHandler update and renders all entities, currently also spawns entities(which might change in the future)

###ParticleFactory
Creates particles.
Holds different particle functions with each their effect.

###Settings
Settings class holds variable values for other class variables
This is mainly used for balancing and tweaking.

###World
Holds game world and objects.

###Artifact
Background element that is only rendered.
Fx. particles that has stopped moving.
This is done to increase performance.

###DungeonExit
Dungeon exit object for exiting game level.
Will make players enter shop menu state.

###Entity
Entity base class. Holds base values for all entities.
An entity is any interactable ingame object.

###MoveableEntity
Child of Entity Class. Holds functions and variables for all movable entities.
A MoveableEntity is any entity that can move.

###Wall
Child of Entity Class.
Creates impassable wall entity.

###Agent
Child class of MovableEntity class. Parent class for entities that can die.

###Enemy
Child class of agent. Enemy class creates agent that targets players.

###Player
Child class of agent. Creates controllable player object.

###Gold
Child class of Entity. Creates and renders gold object.

###Projectile
Child class of MoveableEntity. Creates projectile entity.
Projectiles will damage agents in accordance to who shot it.
(Enemies will hit players, players will hit enemies)

###Floor
Child class of Tile. Creates background tile for level.

###Tile
Tile base class.
Tiles are background elements.

###Element
Base class for GUI elements

###PlayerUI
Creates player interface

###ShopKeeperMenu
Creates interactable player shop for upgrading of weapons and armor.

###Slider
Child class of Element. Creates slider element for UI.
An example would be the health slider ingame.

###TextBox
Child class of Element. Creates a text box element on screen.

###InteractableElement
Child class of Element.
Base class for all interactable UI elements

###Button
Child class of interactableElement class.
Creates interactable button element for the UI.

###ItemElement
Child class of InteractableElement
Creates interactable item element for shop menues.
An example would be the item choices inside of the shop.

###Item
Item base class. Holds item level.

###Armor
Child class of Item
Armor class item.

###Weapon
Child of item class.
Creates weapon specification for players.
(Controls how the player attacks)

###Bow
Child of weapon class.
Creates bow item for player.
(Currently not in use)

###Particle
Particle base class

###BloodParticle
Child class of Particle. Creates blood particle effect.