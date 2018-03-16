# Simple Example of a mini-game

## 1. Introduction


## 2. Creating the assets

Inkscape is a really powerful and easy to use vectorial graphics software.

## 3. Mini-game

Create a directory `mygame` and create two other files `index.html` and `storyboard.json`.

The file `index.html` contains the skeleton of a crazybiogame and is as follows:

```html
<!DOCTYPE html>
<head>
<script type="text/javascript"></script>
</head>
<body>
<div id="game">
<header></header>
</div>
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
    "class":"lock.digitlock[4]",
    "description": "A Safe...",
    "exit": 1234
  }
]
```