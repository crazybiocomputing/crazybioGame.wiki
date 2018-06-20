## 1. General Properties

### 1.1. Property `id`

A unique numerical identifier beginning at 1 (one). The number 0 (zero) is reserved for comments, author(s), additional description, pre-requisites, history, license, etc.

### 1.2. Property `description`

A comment describing the object. It is useful and more convenient &mdash; human readable &mdash; than the ID.

### 1.3. Property `display`

The property `display` is used to describe how to render the object in the scene. Most of the time, this is dedicated to the `sprite` objects. 
There are two sub-properties in this object:
- `path`: Indicates the asset path (image, video, etc.)
- `position`: An array containing the X,Y-coordinates of the assets (top left corner).

### 1.4. Property `layout`
There are three sub-properties in this object:
- `title`: 
- `content`:
- `graphics`:

#### 1.4.1. Property `title`

#### 1.4.2. Property `content`

#### 1.4.3. Property `graphics`

This property defines the asset. The asset may be an image (jpg, png, svg, gif,etc.), a video or an audio file. This file must be compatible with the web standards.

##### 1.4.3.1. Property `path`
The asset path. 

##### 1.4.3.2. Property `animate`

This property describes a css animation. **TODO**

##### 1.4.3.3. Property `style`

### 1.5. Property `action`
Specific properties describing the behavior of the objects. See section 2.2 for details.

#### 1.5.1. The events
##### 1.5.1. Event `onclick`

Objects like `item`, `target`, and `machine` are usually not displayed in the `scene` but rather are displayed via a popup window when the user clicks at a specific location in the `scene`. This **clickable area** is defined in the property `click` as an array.

- First element of the array is a character:
   - **"C"** for circle
   - **"R"** for rectangle
   - **"P"** for polygon
- Next elements of the array depend of the geometry type, the other elements of the area is:
   - A circle `["C",x,y,radius]`
   - A rectangle `["R",x,y,width,height]`
   - A polygon `["P", "x0,y0 x1,y1 ... xn,yn"]`

##### 1.5.2. Event `ondisplay`

##### 1.5.3. Event `onuse`

##### 1.5.4. Event `onsuccess`

#### 1.5.2. The actions

##### 1.5.2.1. Action `new_nodes`

Add new objects to the parent object (the `scene` the current object belongs to).

##### 1.5.2.2. Action `del_nodes`

Delete objects of the parent object (the `scene`).

##### 1.5.2.3. Action `popup`

### 1.6. Property `features`

#### 1.6.1. Property `draggable`
#### 1.6.2. Property `exit`
#### 1.6.3. Property `download`
#### 1.6.3. Property `form`

## 2. Specific properties
### 2.1. Object `scene`
The `scene` contains one or more **areas** defined as an array of `children`. Some of these areas just contains  displayed object and cannot be triggered by a user interaction. Other areas are **clickable** and can trigger the display of a popup window, of new object(s) or an `item`.

#### 2.1.1 Property `children`
The property `children` is an array of areas. Each area is defined as an object containing two properties `id` and the type of action (`click` or `display`).

```javascript
...
  "children": [23,24],
...
```

### 2.2. Object `machine`
In the property `params`, you may configure the `machine` with the following properties.

#### 2.2.1. Property `params.exit`
This property is mandatory for the `machine.lock` and contains a **number** or a **string** allowing the &mdash; successful &mdash; game exit.
#### 2.2.2. Property `params.background-color`
This property defines the background color of the `machine`. The syntax is <kbd>#</kbd> followed by the color in hexadecimal (Ex: ```#fff``` for white color).
#### 2.2.3. Property `params.theme`
This property defines the theme of the `machine`.

### 2.3. Object `item`

An ̀ item` is an object that you can store in the **inventory**.

### 2.4. Object `target`

A `target` is an object interacting with an `item` to trigger a new action.

### 2.5. Object `sprite`

A `sprite` is an object existing as its own. It can be a simple decorative element or a movable element (piece of a puzzle game) but don't trigger any kind of action.
