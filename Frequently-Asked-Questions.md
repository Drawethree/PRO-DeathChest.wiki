***
## Q: What server versions are supported ?
PRO DeathChest is supported on Minecraft server versions **1.8.8**, **1.8.9**, **1.9.x**, **1.10.x**, **1.11.x**, **1.12.x**, **1.13.x**, **1.14.x**, **1.15.x** and **1.16.x** . On other version plugin was not tested so its not supported.

***
## Q: I have issue! Where can I report it ?
I do apologize for any issue you encounter. Fortunately, I am here to help you as quickly as I can. Please report the issues [**here**](https://github.com/Drawethree/PRO-DeathChest/issues), or contact me on [**My Discord**](https://discord.gg/N5jyxg35PD) server.

***
## Q: DeathChests are not spawning even if I set up permissions right. What is wrong?
Most likely you put your `expire_groups` in _config.yml_ in wrong order. Please make sure the first one group is with **highest** permission e.g. **admin**, and the last one is default. Also from version **3.3.3** there is permission **deathchestpro.player** which gives players default permissions to manage chests. If the issues still persist, please enable `debug_messages` in _config.yml_ and see what happens when player dies.

***
## Q: There are some holograms that are not removed. How can I remove them ?
Sometimes some holograms do not remove even if DeathChest is looted. This issue often occurs when your server was shut down inappropriately. I recommend using vanilla command `/minecraft:kill @e[type=armor_stand,r=3]` to remove holograms close to you. This issue should be fixed on plugin version **3.3.4** and higher.

***
## Q: Are chests protected against lava? Does chests spawn in lava?
Yes, chests can be protected against lava. There are config options `lava_spawning` and `lava_protection`. Option `lava_protection` builds a glass cage around the chest and `lava_spawning` simply allows spawning chests in lava.