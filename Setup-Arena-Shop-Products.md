In AdvancedMobArena, each arena can have its own shop with own products. These products can give you custom items, execute commands, being available for certain kits only and locked/unlocked during the game.

Let's create a product, that will be available to purchase for certain kit and only after a certain arena round. This product will give us some custom item and execute a command.

Open /ama editor, click Arena Manager, select an arena, and click on Shop Manager:
![](https://iili.io/tuJqTQ.jpg)

Click on Shop Products:
![](https://iili.io/tuJFvj.jpg)

Click on New Product:
![](https://iili.io/tuJKyx.jpg)

Enter unqiue product identifier (do not use spaces and special characters), let's say test:
![](https://iili.io/tuJ23u.jpg)

Product is created. But it's empty. Let's fix it. Click on product in GUI:
![](https://iili.io/tuJBjV.jpg)

First, we set [Game Events](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Game-Event-Triggers) when this product will be locked/unlocked for purchase. In our case we will lock it at game start and unlock at the 2nd round. We use GAME_START true and WAVE_START 2 triggers:
![](https://iili.io/tuJCZB.jpg)
![](https://iili.io/tuJoCP.jpg)

For required kits, we add tank kit. Other kits won't be able to purchase this product:
![](https://iili.io/tuJxG1.jpg)
![](https://iili.io/tuJz6F.jpg)

For commands, we add a command to heal the buyer [CONSOLE] heal %player%:
![](https://iili.io/tuJT3g.jpg)
![](https://iili.io/tuJuaa.jpg)

In product items, we add our custom prepared item:
![](https://iili.io/tuJA8J.jpg)
![](https://iili.io/tuJRyv.jpg)

The same item we will set as a product preview:
![](https://iili.io/tuJYjp.jpg)

Let's try it in game! Type /ama shop and purchase the product:
![](https://iili.io/tuJaZN.jpg)
![](https://iili.io/tuJlnI.jpg)
![](https://iili.io/tuJ0Gt.jpg)