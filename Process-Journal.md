# About
This is a log of the process it took to design the level. The newest entries will be at the bottom of the page. Scroll to see the timeline!
# Entries
**07/10/2020**

For the initial design of the map, I'm thinking of a rotationally symmetric map that's split in the center by a valley of DEATH that has a few bridges over it. Each side will have its own cove area which will be the team's spawn point. The spawn points will connect to the central valley room with several tunnels and walls. Refer to the following entry for a drawing. Without knowledge of how Quake works as a game, I'm not sure if any initial design will be good, so this will be a shot in the dark. Future iterations will improve on that. 

***

**08/10/2020**

Here is the map I made. Each side has rotational symmetry and is separated by a crevasse in the center of the map. You can hop down from the upper deck to the lower deck through this gap and you can walk down in 3 locations per side. There are 4 rooms on each side, 2 per deck and they're all connected by several halls. Obstacles are placed in the way to impact the line of fire encouraging you to either get close or to run away. The main room is left with little obstacles to encourage long-range. 
![08-10-2020-UpperDeck](https://github.com/sim2kid/Quake-Map/blob/master/map%20topdown/08-10-2020-Upper.jpg?raw=true)
![08-10-2020-LowerDeck](https://github.com/sim2kid/Quake-Map/blob/master/map%20topdown/08-10-2020-Lower.jpg?raw=true)

***

**16/10/2020**

I decided to redesign the map to more fit the theme of a Death Match and to follow Romero's advice of avoiding symmetry and decorating the ceilings. For the most part, I kept the center room that divides the map in two. I offset the bridges to favor either one side or the other. The rooms surrounding it are set up to have tons of obstacles and height differences for two opponents to fight in. There are more ways down to the lower level than there are to the upper level which forces the gameplay into small hallways where it's hard to avoid getting shot. At the same time, a lot of drop-down points can be used as an advantaged place to shoot down oncoming enemies.
![2020-10-16](https://github.com/sim2kid/Quake-Map/blob/master/map%20topdown/2020-10-16.jpg?raw=true)

***

**17/10/2020**

I've now made a rudimentary version of the level in TrenchBroom. You can see the files of that commit [here](https://github.com/sim2kid/Quake-Map/releases/tag/dev0.1). I left out the details for the level so I won't have to redo them all after testing. The next step is to get some playtesters and see what needs improvement. A tour of the level is embedded below.

[![YouTube thumbnail](https://img.youtube.com/vi/jTWgdddNJ7c/hqdefault.jpg)](https://youtu.be/jTWgdddNJ7c)

***

**24/10/2020**

After a round of player testing, I made some changes to the map. Starting off, the first complaint was the ease of killing with the Rocket Launcher, so that's the first thing I changed. I replaced the Rocket launcher with a Granade launcher. The largest problem was camping, so by switching out the mega weapon, I was hoping to reduce that. There was also a lot of complaints on pick up locations and amounts, so I reduced some of the ammo amounts and moved around other pickups. I also had a bug where the super shotgun fell from its perch in the drop-off area, so I changed that to a room where you have to jump into to get the weapon. We'll come back after another round of testing and make changes!

***

**27/10/2020**

After another round of testing, we have more responses on how to change the map! Let's start off with the results. Changing the rocket launcher seems to have raised the average enjoyment by 3/10 points. But the grenade launcher is just as powerful as the rocket launcher due to the map's small area. To combat this, So to combat this, I switched the grenade launcher and super shot gun's locations and reduced the number of rocket pick-ups (and since you pick up the launcher with 5 ammo, I may remove the rockets all together). I also textured and lit the entire map following the rules of Romero. I got comments saying that the playtesters like the geometry of the map as well. If the mega weapon problem is solved, the map should be a lot more balanced than it was before making the game much more fun!

The map release v1.0 is also available [here](https://github.com/sim2kid/Quake-Map/releases/tag/v1.0)

You can see the tour and explanation video on youtube here:
[![YouTube thumbnail](https://img.youtube.com/vi/WM8Ikb_x31E/hqdefault.jpg)](https://youtu.be/WM8Ikb_x31E)

***