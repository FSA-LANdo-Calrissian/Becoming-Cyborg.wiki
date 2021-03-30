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

Now that you understand the flow, adding the quest should be slightly easier. The first step is to make the NPC and add it to the NPC group in the scene. ezpz. The NPC should be initialized and you need to use the .setName method on it in order to give it a name. **The name needs to match the questKey in your quest object.** This NPC's name is what determines your quest. It is important that it matches properly. 

Example: ![https://i.imgur.com/VE0VyoA.png](https://i.imgur.com/VE0VyoA.png)

