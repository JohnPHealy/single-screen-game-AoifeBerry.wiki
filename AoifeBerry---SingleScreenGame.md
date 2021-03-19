Welcome to the single-screen-game-AoifeBerry wiki!

For this assignment I decided to make a side-scrolling platformer, I went with a desert kind of theme. The main idea for the level was originally to be a treasure hunter game where you collected chests or gold coins to proceed. I used the reaper sprite as a placeholder to make sure that the sprite would flip when turning. I ended up really liking it so kept the sprite in and changed the level a little bit so that it’s a ghost collecting souls to bring to the blue fire at the end of the level.

The first thing I did was draw out a very simple level shape with where I wanted the main cameras to focus and where you would start and finish the level. After that I went into the unity file and placed down the Whitebox world. My next step was to get the basics working. I got the character to move and jump around, then implemented the elevator and the water. Making it so that the elevator was a waterfall. My next step was to make an enemy, I had a few ideas, but I settled on the scorpion as I felt it fit with the theme. I didn’t want them to be killable, so you had to focus more on dodging than fighting back.	

![](https://media.discordapp.net/attachments/612849777696309248/822466053829165106/IMG_20210319_134603.jpg?width=720&height=440)

![](https://cdn.discordapp.com/attachments/612849777696309248/822464131051421726/enemy.png)

After the enemy was working and able to walk back and forth, I started working on a health bar and health in general. I made it so that if you walked into one of the enemies it would take a section of health, I then made some of the water pools into lava that if you fall into them it would also deal damage.  

![](https://media.discordapp.net/attachments/612849777696309248/822464123949678605/healthbar.png)

I worked on the cameras next, I originally had six cameras but some of the feedback said that the cameras changed too much and that they didn’t give enough information at times. I made it so that at the start it shows you the entire level, as you get to each of the three sections containing a soul it will zoom in to show just that area, when you move onto the next area the camera will change its view to that area. 

![](https://cdn.discordapp.com/attachments/612849777696309248/822464147567673364/end_level_main_camera.png)

My next step was to make a pickup, which I changed into a soul. I set it up that when you walked into the soul, it would add points to a hidden variable, you needed to collect three souls and then walk into the blue fire at the end to finish the level. If you walk into the fire without the souls, it will let you know what you need to do. As you pick them up an image will appear on the right of the screen letting you know that you have it. 

I changed a few things after the playtest session that we had. A few people said that the camera moved too much or didn’t show enough so I took out a few cameras and tried to make it smoother and more informative. One person requested that the player be able to jump in the water, so I changed the layer so that was possible. People said that the game seemed a little bare, so I made the level bigger with more jumps and more platforming and later added more enemies to try and make it more difficult. Someone pointed out that the health bar didn’t look enough like a health bar, so I added a heart to make it more obvious.  

I added a menu and a pause button as well to make it easier to restart or quit the level. When you complete the game, you can restart or quit as well. the last things I added to the game were the images, sprites, and the background song. All the background art and the tile art are mine. The only things that aren’t mine are the player sprite and the background music. 

Assets used: 

[ background music - Small Adventurers (music loop) by ShadyDave.  (Found on freesound.org) ](https://freesound.org/people/ShadyDave/sounds/471510/)

[Small grim reaper main character- found on hiclipart.com](https://www.hiclipart.com/free-transparent-background-png-clipart-dflkn )

Other art was made in photoshop. 
	 
