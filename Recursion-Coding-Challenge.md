## Base Code
The challenge saw us walking through Dan Shiffman's original challenge while explaining the functionality of each line of code.

```javascript
function drawCircle(x, y, d) {
  ellipse(x, y, d);

  if (d > 2) {
    let newD = d * 0.25;
    drawCircle(x + newD, y, newD);
    drawCircle(x - newD, y, newD);
  }
}
```
Together with the audience, we walked through a simple recursive function that drew an increasingly smaller circle with each call. We explained the importance of if statements and their role in serving as a base case to stop the function from recurring.
```javascript
function draw() {
  background(0);
  stroke(255);

  noFill();
  drawCircle(300, 200, 600);
  noLoop();
}
```
JavaScript's draw function was also used and explained along with the uses of functions in general.

## Audience Submitted Code
During the presentation, encouraged the audience to make their own creative changes and suggested simple changes such as the color and size of the shape. Here are a few examples of what others did with the base code.


![mlcoding](https://user-images.githubusercontent.com/38866103/59053926-891b0c80-8860-11e9-998c-fa0ee3d1006b.PNG)
![vmcoding](https://user-images.githubusercontent.com/38866103/59054106-fa5abf80-8860-11e9-975b-a6ea2b67cfab.PNG)

