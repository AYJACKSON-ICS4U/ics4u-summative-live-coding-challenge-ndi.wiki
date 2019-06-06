## Math Concept: Factorials

Factorials are represented with the symbol !.

This symbol takes the number beside it and multiply's it's self by it's self minus 1 until it reaches 0.

So !4 is equal to 4*3*2*1 or 24 

If we want to put this in a program we can program it like this in Java Script
```javascript
var factorial = function(n) {
	// base case: 
	if(n===0)
	{
	   return 1; 
	}
	// recursive case:
	return n*(factorial(n-1));
}; 
```

## Computer Science Concept: Recursion
The computer science concept that this relates to is fairly obvious it's recursion.

Recursion is when you call on a function then it will will call on it's self within it's self but changing the way it call on it's self slightly.
```javascript
// Recursively draws shapes
var drawShape = function(x, y, radius) {
    // Divides radius by 2 on each recursive call
    var newRadius = radius/2;
    
    // Randomly selects colour on each recursive call
    fill(random(255), random(255), random(255));
    
    // Draws shape based on divisibility
    if (floor(newRadius) % 2 === 0) {
        ellipse(x, y, radius, radius);   
    } else if (floor(newRadius) % 5 === 0) {
        rect(x, y, radius, radius);
    } else {
        triangle(x, y, x + random(20), y, x + random(20), y + random(20));
    }
    
    if (newRadius >= 2) {
        drawShape(x - 15, y - 15, radius - 20);
        drawShape(x, y, newRadius);
        drawShape(x, y, newRadius - 15);
    }
};

// Draws artwork
drawShape(width/2, height/2, 600);

```