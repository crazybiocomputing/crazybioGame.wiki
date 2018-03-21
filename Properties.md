## 1. General Properties

### 1.1. Property `id`

A unique numerical identifier beginning at 1 (one). The number 0 (zero) is reserved for comments, author(s), additional description, pre-requisites, history, license, etc.

### 1.2. Property `description`

A comment describing the object. It is useful and more convenient &mdash; human readable &mdash; than the ID.
### 1.3. Property `layout`

#### 1.3.1. Property `title`

#### 1.3.2. Property `content`

#### 1.3.3. Property `graphics`

This property defines the asset. The asset may be an image (jpg, png, svg, gif,etc.), a video or an audio file. This file must be compatible with the web standards.

##### 1.3.3.1. Property `path`
The asset path. 

##### 1.3.3.2. Property `animate`

This property describes a css animation. **TODO**

##### 1.3.3.3. Property `style`

### 1.4. Property `params`
Specific properties of the `machine`. See section 2.2.

### 1.5. Property `new_nodes`
Add new objects to the parent object (the `scene` the current object belongs to).

### 1.6. Property `del_nodes`
Delete objects of the parent object (the `scene`).

## 2. Specific properties
### 2.1. Object `scene`
#### 2.1.1 Property `children`
The property `children` is an array of clickable areas. Each area is an object containing two properties `id` and `click`.
When the  user clicks in the area defined in `click`, the object `id` is displayed/activated.

### 2.2. Object `machine`
In the property `params`, you may configure the `machine` with the following properties.

#### 2.2.1. Property `params.exit`
This property is mandatory for the `machine.lock` and contains a **number** or a **string** allowing the &mdash; successful &mdash; game exit.
#### 2.2.2. Property `params.background-color`
This property defines the background color of the `machine`. The syntax is <kbd>#</kbd> followed by the color in hexadecimal (Ex: ```#fff``` for white color).
#### 2.2.3. Property `params.theme`
This property defines the theme of the `machine`.

