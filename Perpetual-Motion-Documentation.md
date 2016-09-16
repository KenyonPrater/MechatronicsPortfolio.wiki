

### Adding buttons

Defining a function
```javascript
Scene1.prototype.lifterUpFunction = function () { // Define a function that the button will call when touched
  PERPETUALMOTION.master.events.raiseLifter(); // Call an event on the arduino
};
```

Creating the button
```javascript
this.lifterUpButton = new TextButton(windowWidth/22, windowHeight/2, 6*windowWidth/22, 100, 'green', 'Raise Lift', {size: 16}, this.lifterUpFunction, 'rect');
///Construct a text button. Arguments are: xPosition, yPosition, width, height, color, text, attributes, buttonTouchedFunction, shape
this.addActor(this.lifterUpButton);
// 'this' (Scene1) extends Scene. This adds the actor to the scene.
```