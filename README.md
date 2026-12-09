# Molecule Masher
<img width="516" height="76" alt="image" src="https://github.com/user-attachments/assets/7544c1ce-c167-405c-a28f-6a6cc653df1b" />

### Submission for the Virtu Hack Hackathon

A browser-based game that utilizes simplified models of atoms and molecules to allow for students to engage with their chemistry fundamentals in new and engaging ways. This game has the player firing elements on a board, with the goal of forming the goal molecule.

## How to play
The main goal of the game is fairly simply to understand. After clicking start, you will be asked to form a number of a specific molecule. This can be done by firing orbs that represent some common elements. Shots will be put in place after hitting the ceiling or other elements, but will bounce off walls, so feel free to make some fun shots! Until you have formed the compound listed, any other combinations of elements will not result in a molecule forming.

The game will end if you fill the screen with no room to make new elements.

The types of elements are as listed below:

**C - Carbon**

**H - Hydrogen**

**O - Oxygen**

**N - Nitrogen**


Before you shoot an orb, there will be an arrow indicator of the direction you are aiming in. This arrow has two purposes, as it'll both guide you and also match the color of the element you'll shoot next! You can refer to the colors above to see which element corresponds to which hue.

One important thing to note is that if you have your mouse close to the bottom of the screen, you'll see the arrow change to a dark red color. This means your shot is invalid, and you just need to move your cursor.


There isn't a real end to the incoming compounds, so just aim for a high score!


Included Compounds:


**Ammonia**

**Carbon Monoxide**

**Carbon Dioxide**

**Carboxylic Acid**

**Dihydrogen Monoxide**

**Hydrogen Cyanide**

DISCLAIMER: The formation of compounds has been generalized for the sake of playability, and does not take into account atom rotation, position, etc. This game is not meant as actual representation of molecule formation, but more a way to memorize what elements make up some common compounds

## How it works

This website is entirely made from HTML, CSS, and JavaScript elements. The game itself uses the HTML **canvas** element to draw all the elements on the board and the elements firing. The internal JavaScript logic is used to dictate which tiles are occupied, when the molecules should dissolve, and so on. 

## Running it locally

As this is hosted on an active GitHub page (as of writing this), this website should be accessible via that page. Otherwise, the files can be downloaded and placed in a folder without changing the hierarchy of the files to recreate the site locally. 
