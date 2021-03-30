# So you wanna make a quest now

The process is very simple, but first, let's understand the flow so that we can understand how it all works. (I am so sorry for this giant block of text).

* Please note that all numbers listed here are subject to change

When you talk to an NPC, the interaction will test and see if that NPC has a name or not. If it does - that means it's an NPC that belongs to a quest. If not, it will play the generic NPC dialogue (that we haven't fully implemented yet, actually). This is done in the overlap in FgScene.

If your NPC has a name, it will then call the corresponding dialogue. That dialogue is going to have the NPC introduce the quest for us. Currently, you're forced to accept the quest, but you do not have to complete it. Once the dialogue is done, quest.startQuest is called and runs the initial set up functions for our quest. This set up function's goal is to....well, set up the quest environment for us. This means you'll need to spawn whatever monsters/items/objectives you want the player to do here, as well as initialize any sort of tracking system you want used here. 

After that's done, the player goes about and does his/her/their own thing. If they are to complete part of an objective, your tracking system should pick up on it and emit an updateQuest event with the quest key attached to the event name (will expand later). This tells our quest class to run the update requirements method, which runs all of the update functions in our update array. These functions are in charge of keeping track of the progress of the game and to set the objectiveReq to true once completed. 

Upon talking to the NPC again after initializing the quest, he should start talking to you about whether or not the your quest is completed. This is checked by the isStarted and isComplete keys in the quest object. If isStarted is true and isComplete is false, it will run the quest.completeQuest method. This method will check to see if all of your objectiveReqs are set to true or not. If they are, you are done with the quest and sent to the rewards dialogue. If you are not done yet, it will send you to the dialogue for when your quest is not yet completed.

You will receive your rewards during the rewards dialogue. This is based on the reward key in the quest object. It will iterate through the array and pass out the items in that array. If it's an iron, you will get +50 iron in inventory. If it is a potion and you are missing health, it will heal you for 10 health. If you are at max health, it will just drop the potion(s) by your feet. Afterwards, the isComplete will be set to true. Now, anytime you talk to the NPC, the final "You've completed my quest, thanks!" message will be the only one that plays. 


***

## How to actually add a quest

### Making your NPC 

Now that you understand the flow, adding the quest should be slightly easier. The first step is to make the NPC and add it to the NPC group in the scene. This needs to be done in the scene where the NPC will show up. ezpz. The NPC should be initialized and you need to use the .setName method on it in order to give it a name. **The name needs to match the questKey in your quest object.** This NPC's name is what determines your quest. It is important that it matches properly. 

Example: 

![https://i.imgur.com/VE0VyoA.png](https://i.imgur.com/VE0VyoA.png)

### Making your quest object

Once this is done, you will need to actually make the quest object. This needs to be added to the src/quests/quests.js file. You will need to add to the current quest object (aka add a comma and a new key/value pair at the bottom). The key is the quest key that your quest will be called by. It should be the same as the name of your NPC. Its value pair is going to be an object with multiple keys, as shown below

{

* key: [string -> your quest key goes here. The same one as the key for this overall object and the name of your NPC],

* title: [string -> Your title goes here. Currently unused at the moment. Probably used for future UI purposes],

* reward: [ array of strings -> The rewards for completing the quest. Currently, only logic is added in for potions and iron, but more can be added easily],

* description: [ string -> A brief description of the quest. Not yet used, but probably for UI purposes, as well],

* objectiveReqs: [ object -> An object with key/value pairs for each objective and their completion status. All the keys will be the objectives, such as enemiesCleared or itemsGrabbed etc..., and all value pairs will be initialized to false (because they're not completed yet)],

* isStarted: false [Needs to be initialized to false. This is used to check if you've already started this quest, so it doesn't start again. Also used in dialogue logic],

* isCompleted: false [Same as above],

* setUp: [array of functions -> All the function logic to set up your quest goes here. Set up functions will be described in more details later],

* update: [array of functions -> All function logic for quest updates go here. Will also go into more detail about this later],

* requirements: [Not implemented yet. I'm thinking it will be an object with key/value pairs of something like level: 8, weapon: fireball where the key is the thing we'll look at and the value is the requirement.]

}

Example: 

![https://i.imgur.com/I462Fu0.png](https://i.imgur.com/I462Fu0.png)

### Making your setup and update functions

Once you're done with the quest object, you'll need to make a new .js file for the setup/upgrade functions in your quest (this can be in one file). 

The set up function needs to, essentially, set up your quest environment. You will need to initialize any trackers you'll be using to keep track of the progress, as well as any enemies, items, etc that you're requiring your player to handle. The "this" context of this function is going to be the quest class itself, so if you need access to the scene, you'll need to use
`this.scene`
and if you want to access the quest object, you'll need to use
`this.quest`. 

Examples: 

Here we initialize the counter and spawn the enemy.
![https://i.imgur.com/6DsVF3c.png](https://i.imgur.com/6DsVF3c.png)

Here, we add it to the group and add the event emitter
![https://i.imgur.com/4920QNU.png](https://i.imgur.com/4920QNU.png)

The update function handles the tracking and completion of your quest. It follows the same "this" context as the set up function. 

