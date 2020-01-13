## Inventory Based Alchemy (IBA)
This section describes the details of this resource and how to implement it into your own mod.

### How this mod works
This is a series of scripts. There is the main script ([IBAAlchemyMenu.obl](https://github.com/katawful/Kat-Oblivion-Scripts/blob/master/Inventory-Alchemy/IBAAlchemyMenu.obl)) that controls inventory management. It features a basic menu that can be attached to an activator of your choice, which when activated brings up the menu with your options (currently Deposit, Retrieve, View, and Done). The first 2 choices start the two respective quest scripts which run during GameMode. They are quest scripts for the global runtime factor (global scripts don't exist in Oblivion).
There are currently two quest scripts, [IBARetrieveAllScript.obl](https://github.com/katawful/Kat-Oblivion-Scripts/blob/master/Inventory-Alchemy/IBARetrieveAllScript.obl) and [IBADepositAllInvRef.obl](https://github.com/katawful/Kat-Oblivion-Scripts/blob/master/Inventory-Alchemy/IBADepositAllInvRef.obl). These quest scripts are only run when needed, so we maintain performance and since they run during GameMode and not another block. Luckily we are able to run both scripts with a fQuestDelayTime of 0.01, essentially letting them run as fast as possible.


### [IBADepositAllInvRef.obl](https://github.com/katawful/Kat-Oblivion-Scripts/blob/master/Inventory-Alchemy/IBADepositAllInvRef.obl)
This quest script walks through the Player inventory, creates [inventory references](https://obse.silverlock.org/obse_command_doc.html#Inventory_Reference) for each unique item in your inventory (including stolen), and takes deposits all of the ingredients to the container reference of choice (ContainerREF from here on out). This method is needed because a simple OBSE [inventory walk](https://cs.elderscrolls.com/index.php?title=Walking_Through_Inventory_Items) and If conditions for each ingredient both can only work on the EditorID/BaseID of each item in the player inventory. They cannot determine the state of items, so we must create temporary references that can store the state of each item for each item during the inventory walk. Since we only care about ingredients we only need to worry about stolen status. This script would need to be expanded if one wishes for a different use case (such as weapon status for depositing weapons).



### [IBARetrieveAllScript.obl](https://github.com/katawful/Kat-Oblivion-Scripts/blob/master/Inventory-Alchemy/IBARetrieveAllScript.obl)
This quest script is comparatively simpler than the previous one. Since we are not retrieving specific items from ContainerREF we can simply use `ContainerREF.RemoveAllItems PlayerREF` and retrieve all of our items including the appropriate states of each.



### IBAonGameGlobal
When looking through the scripts you will have come across this variable. This is a [global](https://cs.elderscrolls.com/index.php?title=Globals) value that we use to determine what state of [IBAAlchemyMenu.obl](https://github.com/katawful/Kat-Oblivion-Scripts/blob/master/Inventory-Alchemy/IBAAlchemyMenu.obl) we are currently at and also to both stop the quests from running and killing the script once it is done working. Quests should never be started twice, and we don't want to have quests that affect our inventory always working. We can iterate this global 