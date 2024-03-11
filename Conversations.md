# Conversations

A conversation is generally a verbal exchange between NPCs, where each speaks at least one line. However, single statements made by a single NPC are sometimes classified as a conversation, and sometimes not. I don't know if any hard-and-fast classification rules exist. Additionally, the assignment of creatures and dialogue to conversations is spread out across several tables, which can make it annoying to track down lines heard in-game. I suggest collating all the sources into a master document, so you can just search for a line of dialogue and instantly know what conversation (if any) it's part of. 

### Structure

* Individual text lines are stored in BroadcastText.db2
* Some (not all) of these lines are organized into conversations in conversation_data
* The creatures used in each conversation are usually identified in conversation_creature
* Some conversations are in conversation_actor, but I'm not sure why they are placed there
* Some conversations are placed in the world in the table conversation

### Activating

* Player->CreateConversation(ConversationID)
* Smart script action 206, SMART_ACTION_SUMMON_CONVERSATION
* Spell effect 219, SPELL_EFFECT_SUMMON_CONVERSATION
* Script command 37, SCRIPT_COMMAND_SUMMON_CONVERSATION
