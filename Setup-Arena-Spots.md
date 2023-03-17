# 📕 Information
In **AdvancedMobArena** you can dynamically change certain parts of the arena map during the game! This may be extremely useful to create (un)lockable doors, change landscape, etc.

In addition to our second region created in [Regions Tutorial](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Setup-Arena-Regions), in this example we will crate a gate to that region. It will be closed when region is locked, and opened when region is unlocked.

# 🪜 Steps
First, we need to create our spot:
1. Go to `Arena Editor`.
2. Click on `Arena Spot Manager`.
3. Click on `Create Spot`.
4. You will be prompted to enter spot identifier. Let's call it `gate`.
5. Spot created. It complains about some things. Let's fix them.
6. Open (click) it.

<div align="center">
<img src="https://iili.io/HXDGLQt.png" alt="1.1" border="0">
<img src="https://iili.io/HXDGiTN.png" alt="1.2" border="0">
<img src="https://iili.io/HXDGsjI.png" alt="1.3" border="0">
</div>
<hr>

Now, we need to define spot area, so it will know where and what blocks needs to be changed:
1. Click on `Spot Setup Kit`.
2. You will get a set of tools. Read their usage descriptions and define the spot area.
3. Use `Save Tool` when you're done.

<div align="center">
<img src="https://iili.io/HXDG6pp.png" alt="1.4" border="0">
<br>
<img src="https://iili.io/HXDGtGn.png" alt="1.5" border="0">
</div>
<hr>

Spot area defined. It's time to create different states for it. Since we need to close and open the gate, it will have two states: `opened` and `closed`:
1. Click on `Spot States`.
2. Click on `Create State`.
3. You will be prompted for state identifier. Enter `closed`.
4. Do the same for `opened` state.
5. Once states are created, we have to (re)build them. Left click the `closed` state and build gate inside the defined spot area.
6. Use `Save Tool` when you're done.
7. Do the same for `opened` state.

<div align="center">
<img src="https://iili.io/HXDGZCX.png" alt="1.6" border="0">
<img src="https://iili.io/HXDGD4s.png" alt="1.7" border="0">
<img src="https://iili.io/HXDGm3G.png" alt="1.8" border="0">
<br>
<img src="https://iili.io/HXDM9yl.png" alt="1.9" border="0">
</div>
<hr>

When all states are created, don't forget to enable the spot:
<div align="center">
<img src="https://iili.io/HXDGpaf.png" alt="2.1" border="0">
</div>
<hr>

Also, we need two [Scripts](https://github.com/nulli0n/AdvancedMobArena-spigot/wiki/Arena-Scripts) to make our spot functional:
<div align="center">
<img src="https://iili.io/HXDGyv4.png" alt="2.2" border="0">
<img src="https://iili.io/HXDMJu2.png" alt="2.3" border="0">
</div>
<hr>

<div align="center">
<h3>Result:</h3>
<img src="https://iili.io/HXDMdjS.png" alt="2.4" border="0">
</div>