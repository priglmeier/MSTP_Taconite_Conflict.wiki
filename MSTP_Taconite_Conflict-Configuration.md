### How to Configure your Server for MSTP_Taconite_Conflict

### Info
MSTP_Taconite_Conflict uses a lot of AI and scripting to create units and squads at AOs, FOBs, Vehicles and Checkpoints.

### Mods
No mods are required.
The scenario should automatically increase the budgets for AI, etc. 

You can use the Disable Game Master Budgets mod by the CEO of Bacon to easily fix budget issues and to allow the AI to properly spawn in the game.
Note - The scenario will work without this, but if you commonly use GM Tools, the budgets may be exceeded and so even with GM mode you will not be able to place additional military tents or vehicles.

https://reforger.armaplatform.com/workshop/5F2944B7474F043F-DisableGameMasterBudgets

### Server Config
Verify that your server.json has the AILimit set to -1 (unlimited)

This option is in the "operating" section:

  "operating": {
    "lobbyPlayerSynchronise": true,
    "playerSaveTime": 120,
**    "aiLimit": -1,**
    "disableCrashreport": false,
    "disableServerShutdown": false,
**    "disableAI": false,**
    "scriptDebug": false
  }