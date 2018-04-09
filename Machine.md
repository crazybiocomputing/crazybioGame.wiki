### 2.4. Machine

The `machine` is an interactive object triggering an action.

There are two main families of `machines`
 - Generic machines
   - `download` - an object used to download file.
   - `form` - using a syntax similar to the [MOODLE Gap Fill](https://docs.moodle.org/34/en/Gapfill_question_type)
   - `formDragDrop` 
   - `formDropDown`
   - `tile` - a _draggable_ object (_e.g._ puzzle pieces)

- Dedicated machine for exit in the game
   - `lockDigit[n]` - 
   - `lockNumerical[n]` - 
   - `lockText[n]` - 
   - `lockKeypad`
 

To select a sub-category of `machine`, the syntax is:
```
  "class": <category>.<sub-category>
```

In the JSON storyboard, a machine of type `download` is defined with the following syntax.

```javascript
...
  "id": 12,
  "class": "machine.download"
...
```