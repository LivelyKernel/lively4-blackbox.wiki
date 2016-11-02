## Assumptions

### 1. Input values can not influence structure of output.
Example:
```javascript
function f(input) {
  if(input.x1) {
    output.y1 = 'blub';
  }
  return output;
}
```

### 2. Input values can not determine whether other input variables influence output variables.
Example:
```javascript
function f(input) {
  if(input.x1 && input.x2) {
    output.y1 = 'blub';
  }
  return output;
}
```