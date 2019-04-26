# Tutorial for creating a mini-game

## 1. Introduction

In this tutorial, we will cover all the things necessary to create your own mini-game with the CrazyBioComputing engine.

## 2. Creating the assets

Inkscape is a really powerful and easy to use vectorial graphics software. For this example, we just need a background image with two circles. Once the sketch is done, you have to export it as a PNG image and choose a width in the range of 600 to 800 pixels, maximum.

Here is an example of what you can do...

![background](images/background.jpg)

| background.png |
|---|
| background image created with Inskscape and exported as PNG| 

## 3. Mini-game

Create a directory `mygame/`. Then, in this directory, create two files `index.html` and `storyboard.json` and a directory `assets/`.

The file `index.html` contains the skeleton of a crazybiogame and is as follows:

```html
<!DOCTYPE html>
<head>
<meta charset="utf8">
<meta name="viewport" content="width=device-width, initial-scale=1.0"> 

<script type="application/javascript" src="../../../javascripts/crazybiogames.js"></script>

<link href='https://fonts.googleapis.com/css?family=Rock+Salt' rel='stylesheet' type='text/css'>
<link href='https://fonts.googleapis.com/css?family=Lato:700' rel='stylesheet' type='text/css'>
<link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.0.13/css/all.css" integrity="sha384-DNOHZ68U8hZfKXOrtjWvjxusGo9WQnrNx2sqG0tfsghAvtVlRW3tvkXWZh58N9jp" crossorigin="anonymous">

<link rel="stylesheet" href="../../css/crazybio.css" />
<link rel="stylesheet" href="../../css/style_crazy.css" />

</head>
<body>
  <header id="banner">
  </header>
  <br>
  <main id="main">
  </main>
  <footer> 
  </footer>
  <script type="text/javascript"> 
    CRAZYBIOGAME.init();
    newGame('./storyboard.json'); 
  </script>
</body>
</html>

```

## 4. Storyboard.json

A mini-game is described in a single JSON file termed **storyboard.json**. This file is an array of various objects belonging to one of these five categories (called `class`, here):
- scene
- item
- sprite
- machine
- lock

This is the main file you need to complete with all the elements you want, to create your mini-game.
For more information on the storyboard , you can go to the [[Storyboard page|Storyboard]] of the Documentation.

Now, let's a see an example of mini-game to understand its structure.

## 5. Learning through a simple example

```javascript
[
  {
    "id": 1,
    "class":"scene",
    "description": "A scene",
    "children": [2,3],
    "media": {
      "image": "assets/background.jpg"
    }
  },
  {
    "id": 2,
    "class":"machine.download",
    "description": "Download...",
    "content": [
      "<p>Click on the icon below to download the image... </p>",
      "<p>...and display it in ImageJ.</p>"
    ]
  },
  {
    "id": 3,
    "class": "machine.lockNumerical",
    "description": "TV lock channel",
    "display": {
      "position": [240,120],
      "width": 120,
      "height": 120,
      "media": {
        "image": "../../assets/lock_symbol.png",
        "focus": ["C", 60, 60, 60],
        "style": {
          "display": "none"
        }
      }
    },
    "features": {
      "exit": 3482,
      "message": [
        "<p>Congratulations!!, you win. Click on the button to go to the next game.</p>"
      ],
      "theme": "metal"
    }
  }
]
```
This is the **storyboard.json** of a mini-game where you must download an image and get a code from it, then input it in the lock to end the mini-game. 

At start this might be a little bit complicated but we will decorticate the code, object by object, to make it more clear.

### 5.1. The Scene and the graph

On top of any mini-game, there is always a `scene` object defined as follows in the `storyboard.json`

```javascript
{
  "id": 1,
  "class":"scene",
  "description": "A scene",
  "children": [2,3],
  "media": {
    "image": "assets/background.jpg"
  }
}
```
You can see that it is defined by an id, a class, and a path of an image.
The first thing important to notice here is the `children` property. A mini-game is built like a tree, this is what is called the **graph** .  
At the "root", we have a scene and from this scene, you have access to a certain number of elements in the game (the "branches"). The `children` serve to refers all the elements that you can access from this scene. They are described with their id. 
 
### 5.2. Objects in the storyboard

In this scene, we have two objects:
- a `machine` for downloading the image and display it in order to read the code.
- a `lock`to enter the code.

For the `machine`:

```javascript
{
  "id": 2,
  "class":"machine.download",
  "description": "Download...",
  "content": [
    "<p>Click on the icon below to download the image... </p>",
    "<p>...and display it in ImageJ.</p>"
  ]
}
```
This is the element that allow the player to download the image. It is defined by an id, a class and a small text (`content`).

For the `lock`: 

```javascript
{
    "id": 3,
    "class": "machine.lockNumerical",
    "description": "TV lock channel",
    "display": {
      "position": [240,120],
      "width": 120,
      "height": 120,
      "media": {
        "image": "../../assets/lock_symbol.png",
        "focus": ["C", 60, 60, 60],
        "style": {
          "display": "none"
        }
      }
    },
    "features": {
      "exit": 3482,
      "message": [
        "<p>Congratulations!!, you win. Click on the button to go to the next game.</p>"
      ],
      "theme": "metal"
    }
```
This is the element where the player must input the code to win the game. It is described by an id, a class, a small text and the exit code `exit`. Notice that the lock is a part of the class `machine`.
The property `display` regroup all the informations needed to display the image of the lock such as height, width or a position.
The property `focus` define a clickable zone to interact with, and its dimensions.
Here, the code is a combination of 4 digit but there are others locks with other combinations.

## 6. To go further

This simple example don't use all the possibilities that offer the Crazybiocomputing engine. There are others objects that you can use to create your mini-game (such as sprites or items).
All of them (and the way to use them) are described in the documentation so don't hesitate to check them.
- [[Sprite |Sprite]]
- [[Items |Item]]
- [[Machine|Machine]]
- [[Scene|Scene]]



