Welcome to the WuggaWugga wiki!

A note on Assistants:

The term assistant is used in a variety of contexts within the game/code. As such, it is useful to be pernickety about naming...

The data defining each level will contain a list of assistants that are available to the user on that level. This is known as the Assistant Roster. In game terms these are the palette options the user sees and it is from the Roster, that the relevant menu (palette) options are built. These are contained in instances of AssistantUIButton, which define the controls (the menu options) that the user clicks to select a particular assistant. AssistantUIButtons also carry information taken from the level data that define the type of assistant, the colour, (TODO: behaviour) etc.

When the user clicks on one of the AssistantUIButtons an appropriate Assistant object is created and this is stored in the Session object, where it is housed in a pygame.sprite.GroupSingle. At this stage in the game, the user will see a shadow of what the assistant will look like when it is placed on the level - but importantly, it hasn't been placed on the level yet.

When the user has found a position for the assistant, they click to place it into the level. When this happens, the Assistant object is added to a pygame.sprite.Group stored in the Level object. And from there it will be drawn until (maybe TODO: it's position is changed or) the level ends/restarts/etc. The 

