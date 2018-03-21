# Tutorial for creating a mini-game

## 1. Introduction

In this tutorial, 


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
<script type="text/javascript" src="path/where/is/crazyBioGame/dist/crazybiogame.min.js"></script>
</head>
<body>
<div id="game">
<header></header>
<footer></footer>
</div>
<script type="text/javascript">
  let game = XzyBio.newGame('storyboard.json');
  game.run();
</script>
</body>
</html>
```

## 4. Storyboard.json

A mini-game is described in a single JSON file termed **storyboard.json**. This file is an array of various objects belonging to one of these five categories (called `class`, here):
- scene
- item
- target
- machine
- lock

### 4.1. The Scene

On top of a game, there is always a `scene` object defined as follows in the `storyboard.json`

```javascript
{
  "id": 1,
  "class":"scene",
  "description": "A scene",
  "graphics": {
    "path": "assets/background.jpg"
  }
}
```


## 4.2. Objects in the storyboard

In this scene, we have two objects:
- a `machine` for downloading the image and display it in order to read the code.
- a `lock`to enter the code.

For the `machine`,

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

For the `lock` 

```javascript
{
  "id": 3,
  "class":"lock.digitlock[4]",
  "description": "A Safe...",
  "exit": 1234
}
```

### 4.3. Connecting the objects to the scene

The last step is to trigger the display of the objects when the user clicks in the respective circles. 


### 4.4. The code

```javascript
[
  {
    "id": 1,
    "class":"scene",
    "description": "A scene",
    "children": [
      {"id":2, "click": ["C",100,50,20]},
      {"id":3, "click": ["C",150,50,20]},
    ]
    "graphics": {
      "path": "assets/background.jpg"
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
    "class":"machine.lockDigit[4]",
    "description": "A Safe...",
    "layout": {
      "title": "A Safe...",
      "content": "Type the code... to exit",
      "graphics": {
        "theme": "metal"
      }
    },
    "params": {
      "exit": 1234
    }
  }
]
```