Reputations should be modified with the following command:

`activeCharacter.ModifyReputation(reputationName, amount)`

Where reputationName is a string containing the reputation and the amount is an integer indicating the amount you'd like to modify the reputation by. This will work for adding or removing reputation.

Example: `activeCharacter.ModifyReputation("Los Santos Citizenry", 5);` //Add 5 reputation to the citizenry faction.

Current Reputation Names [CASE SENSITIVE!]:

* Los Santos Citizenry
* Hunting Lodge
* Eastside Ballas Gang
* Grove Street Family
* Elysian Island Workers
* Hill Valley Church

Reputation Statuses:

0 : Unknown

1-19 : Neutral

20-44 : Known

45-89 : Liked

90-159 : Friendly

160-299 : Respected

300+ : Allied

---- 

Negative Reputation Statuses

Below -10 : Disliked

Below -30 : Hated

Below -100 : Hostile






