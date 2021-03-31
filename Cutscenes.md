# So you wanna add a cutscene to this project?

The cutscenes are divided into a bunch of helper functions, located in cutscenes.js
In there, you'll see 3 helper functions: freeze(), generateDialogueUI, advanceDialogue()

### Freeze

Params: player, scene
Pass in the player object (usually "this.player") and the scene (usually just "this") and it'll prevent the character from moving. This is needed at the start of every dialogue scene.

### helperDialogue

Helper function that we use to shift through each of the dialogue lines. It needs to be .call-ed from your tutorial scene.

Params: textLines, nameTextLines,
textLines: Array of strings -> The order of dialogue to iterate through for your scene
nameTextLines: Array of strings -> The name to place for that dialogue. Needs to be the same length as textLines above.


***

Functions after these helper functions are user generated and control the logic of the cutscene. If there's dialogue, you should call freeze and then transition into the dialogue scene. The dialogue scene should be a separate scene entirely. In order to make and use this function, you will need to import it and call it at the appropriate place in your FgScene.

Example: [Picture](http://prntscr.com/10vejc7)

After you're done making your function and calling it, at the end of the scene logic - if there's any dialogue, you need to launch into a dialogue scene.

Use:

`this.scene.launch('sceneKey', {data to pass into create function of launched scene})`

Example: [Picture](http://prntscr.com/10venbl)

In the create function of that launched scene, you will need to object destructure all arguments and set them as variables to use in your scene. Then you just need to make logic for the scene. 

Example: [Picture](http://prntscr.com/10vegxk)

In your scene logic, you just need two arguments: textLines and nameTextLines. This is the array of strings corresponding to the order of the conversation.

Example: [Picture](http://prntscr.com/110asmr)

After those are made, import and call the dialogueHelper function from the cutscenes.js. Call it, passing in this, textLines, and nameTextLines as arguments. 

Example: [Picture](http://prntscr.com/110apqi)

Almost lastly, you need a way to control the flow of your scene. If you want to use animations and such, I couldn't figure out a way to do that in between the dialogue, so the endScene is what controls my logic of when to play the animations and such. 

Example: [Picture](http://prntscr.com/10verwz)

And finally, you need a function to transition out of the dialogue scene. All it needs to do is emit an event called 'tutorialEnd' in FgScene, which will tell FgScene that the dialogue is over. And then you need to stop the dialogue scene

Example: [Picture](http://prntscr.com/10veusk)

FgScene is already set up to take care of the rest!
http://prntscr.com/10vev3i

