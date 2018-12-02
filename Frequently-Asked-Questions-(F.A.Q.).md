This FAQ is actually focused on the **1.0.747**. Each versions of Craftmoto have differencies.


**Q. Why Craftmoto wont work anymore into 8 ?**

- Craftmoto is a complex plugin and the transition of 1.8 to 1.9 and higher versions is always a problem.  
- Also, Teeepeee wont works on this version anymore, and 1.8 isn't really made for this kind of plugin :
- In 1.8, ressourcespacks doesn't have the "damages" system.
- So, each vehicle will take one vanilla item, in 1.9 and + you can use every "damage" of each item, increasing possibilities.


**Q. Why Craftmoto is automatically disabled at start ?**

- Verify your logs on server starting. If you see the message "_This copy of Craftmoto has exceeded its license limitation."
- It is normal: you are using Craftmoto on two servers or more at the same time and Teeepeee made this plugin for one server per buyer, you can ask him for remove the limit. 
- You can stop your servers with craftmoto, restart both without the plugin and re-add CM on one after a restart.
- If this message keep sending after this, just wait few minutes.

**Q. Some of my files aren't well readed by the plugin, but I well configured them, how can i fix this ?**

- If you are using the default notepad of your PC, you may using [Notepad++](https://notepad-plus-plus.org/download/) which is free, some characters aren't well readed without a software made for configs.
- After, verify if your files is on a .yml AND if they are into UTF-8. 
- Don't use accent on the config.yml, it can result to an error message in the logs.

**Q. I only see items like a shovel flying when I want to put a vehicle. What is this ?**

- It's normal. this item is the center of the vehicle, the seat 0. You need a ressourcepack with the correct "_damages_". 


**Q. Where is the ressourcepack of Craftmoto ?**

- In your craftmoto folder, you have two .zip files : they are the two basics ressourcepacks. If you want do your own ressource pack for Craftmoto, follow [this guide](https://github.com/korbynullevig/craftmoto/wiki/Importing-Models).

**Q. Can we pickup a vehicle from ground to our inventory ?**

- No. The only inventory possible when you pickup a vehicle is the garage, by using `/vgarage`. When you click on the vehicle in garage, it gonna spawn at your feet or his latest location, depending of the main config.

**Q. Does lock system is functional ?**

- No, it seems bugged on this version.