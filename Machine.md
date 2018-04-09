### 2.4. Machine

The `machine` is an interactive object triggering an action.

There are several sub-categories used in the mini-games:
- `lock` - Dedicated machine for exit
- `download`
- `form` - using a syntax similar to the [MOODLE Gap Fill](https://docs.moodle.org/34/en/Gapfill_question_type)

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