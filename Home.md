## Assumptions

### 1. Input values can not influence structure of output.
Violating example:
```javascript
function f(input) {
  if(input.x1) {
    output.y1 = 'blub';
  }
  return output;
}
```

### 2. Input values can not determine whether other input variables influence output variables.
Violating example:
```javascript
function f(input) {
  if(input.x1) {
    output.y1 = input.x2;
  } else {
    output.y1 = input.x3;
  }
  return output;
}
```

### 3. FOR NOW: Function has to be surjective.
In other words: One input variable may only influence one output variable; BUT: one output variable may be influenced by more than one input variable.

Violating example:
```javascript
function f(input) {
  output.y1 = input.x1;
  output.y2 = input.x1;
  return output;
}
```
