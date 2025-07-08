

## Interaction (non-harvest)
I made the general purpose interact component.  The interact component triggers Action Responses, which is a universal way to make things happen in the game.  
A short list of example things that they cause:
* open dialogs (dialog system or domain specific interfaces)
* advance quest objectives
* Start sequences (in-world cutscenes)
* apply combat effects

## Dialog
The dialog system is a node graph connecting npc responses and player choices.  Player choices have predicates indicating whether they are visible.  Response nodes can be flagged as internal, which causes the system to choose the first active player choice and aggregates the response text to the output.  This provides script-like features to designers, wherever an action response can be invoked.
Dialog is fully server-authoritative.  

## Items
I made the item system.  Items are a small structure that hold the static data reference, and a collection of dynamic information such as creation time and dynamic stats.
I created many of the inventories and inventory persistence features.
I maintained the vendor transaction features, ensuring that vendors cannot duplicate or loose items and currency.