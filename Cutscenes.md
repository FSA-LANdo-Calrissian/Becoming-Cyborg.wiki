# So you wanna add a cutscene to this project?

The cutscenes are divided into a bunch of helper functions, located in cutscenes.js
In there, you'll see 3 helper functions: freeze(), generateDialogueUI, advanceDialogue()

### Freeze

Params: player, scene
Pass in the player object (usually "this.player") and the scene (usually just "this") and it'll prevent the character from moving. This is needed at the start of every dialogue scene.

### generateDialogueUI

Helper function to create the text box and the text for the dialogue. Needs to be imported and called with .call(this, arg1, arg2, etc). 

Params: textLines, nameTextLines, Xoffset (default 0), Yoffset (default 0)

textLines: An array of strings. Each index of the array is a line of the dialogue.

nameTextLines: An array of strings corresponding to the speaker of each line of the dialogue. Each index should match the textLines index for the speaker (eg: If Mr. Robot is speaking index 4 of textLines, index 4 of nameTextLines should also be Mr. Robot)

Xoffset/Yoffset: The X/Y values to offset the position of the text box by. Default is 0. Used when the text box spawns off camera. 

### advanceDialogue

Helper function to advance through the text in a dialogue. Needs to be imported and called with .call(this, arg1, arg2, etc).

Params: i, textLines, textBox, nameText, nameTextLines, dialogueText

i: int -> The index to start iterating through the dialogue at. Generally 0

textLines: Array of strings. Same as above.

textBox: The textBox object (should be this.textBox)

nameText: Which name to display on the text box as the speaker. (should be this.nameText)

nameTextLines: Array of strings. Same as in above function.

dialogueText: Which text to display on the text box in regards to what is being said. (Should be this.dialogueText)

The values that say "should be this.xyz" is because the minimap relies on this name to ignore it (aka not make it show up on minimap).


***

Functions after these helper functions are user generated and control the logic of the cutscene. If there's dialogue, you should call freeze and then transition into the dialogue scene. The dialogue scene should be a separate scene entirely. In order to make and use this function, you will need to import it and call it at the appropriate place in your FgScene.

Example: ![http://prntscr.com/10vejc7](http://prntscr.com/10vejc7)

After you're done making your function and calling it, at the end of the scene logic - if there's any dialogue, you need to launch into a dialogue scene.

Use:

`this.scene.launch('sceneKey', {data to pass into create function of launched scene})`

Example: ![http://prntscr.com/10venbl]([Picture](http://prntscr.com/10venbl))

In the create function of that launched scene, you will need to object destructure all arguments and set them as variables to use in your scene. Then you just need to make logic for the scene. 

Example: ![http://prntscr.com/10vegxk]([Picture](http://prntscr.com/10vegxk))

In your scene logic, you just need two arguments: textLines and nameTextLines. This is the array of strings corresponding to the order of the conversation.

Example: ![http://prntscr.com/10vehww]([Picture](http://prntscr.com/10vehww))

After those are made, import and call the generateDialogueUI function from the cutscenes.js. Call it, passing in textLines and nameTextLines as arguments. Then call advanceDialogue with the appropriate arguments. 

Example: ![http://prntscr.com/10venr4]([Picture](http://prntscr.com/10venr4))

The last thing you need is an addText function. This will cycle through your text lines for you with every click (the event listener is made in advanceDialogue function.) After the text is done, it will destroy the event listener and exit the scene. In the example below, that is done with a function called endScene.

Example: ![http://prntscr.com/10veo5v]([Picture](http://prntscr.com/10veo5v))

Almost lastly, you need a way to control the flow of your scene. If you want to use animations and such, I couldn't figure out a way to do that in between the dialogue, so the endScene is what controls my logic of when to play the animations and such. 

Example: ![http://prntscr.com/10verwz]([Picture](http://prntscr.com/10verwz))

And finally, you need a function to transition out of the dialogue scene. All it needs to do is emit an event called 'tutorialEnd' in FgScene, which will tell FgScene that the dialogue is over. And then you need to stop the dialogue scene

Example: ![http://prntscr.com/10veusk]([Picture](http://prntscr.com/10veusk))

FgScene is already set up to take care of the rest!
http://prntscr.com/10vev3i

