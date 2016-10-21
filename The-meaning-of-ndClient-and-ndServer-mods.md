### The meaning of ndClient and ndServer mods

To prevent code duplication, we've set two ND mods that can be reused in any PvP or cooperative mission made by ND mission making team. 

**ndClient**

Contains the client-side scripting code, functions, audio, images and videos that can be reused across the ND mission pack. To keep the missions small, prevent duplication of code, ease up enhancements and bug fixes, please put shared mission code inside the ndClient mod.

**ndServer**

Contains the server-side scripting code. This mod prevents other communities from simply stealing the mission contents and hosting them on their own server. ndServer mod is only used on the server and client shouldn't have it in it's modset.