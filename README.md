# Bearry-go-round 🐻🎠✨
Interactive 3D Carousel Card <br>
Created by Bhornlumpar Sammasit (Bee)<br>
This project was a part of MEDP234 Creative Code | CUNY Hunter College

## 01 - Project Overview
For this project, I want to create a colorful carousel card. Instead of using horses or people riding and moving inside the carousel like in general, I plan to use bear images with distorted shapes created using the p5.warp function. I think this will make the project more unique and visually interesting. <br>
📋 [Proposal](https://miro.com/app/board/uXjVEIB9cls=/?share_link_id=285724255622)

## 02 - Live Demo
[Click here to see my carousel 🎠 ](https://editor.p5js.org/Bee-bs/sketches/06YVJ3WkV)

## 03 - Inspiration
As the holiday season approaches, I feel that the carousel is one of the iconic symbols of holidays and carnivals, bringing a sense of joy, nostalgia, and playfulness. I wanted to create something memorable that not only captures the festive atmosphere but also reflects my artistic identity and personal style. The carousel begins as a silent, lonely world, motionless at first. But once the viewer interacts with it, it gradually comes to life.<br>

“The carousel only comes alive through human interaction.”

## 04 - Concept Development

### Initial Sketch
<img src="images/Inspiration.png" width="300"> <img src="images/Inspiration_2.png" width="300"> <br>
`1st Draft (Left side):`<br>
I want play around with the colorful color pallet with the background that feel like a ball pit or ball house, with lots of balls moving left to right and up and down. create more natural movement and physics. <br>
`2nd Draft (Right Side):`<br>
I felt overwhelmed by my first draft because there was too much movement happening all around the carousel. Therefore, I tried to change the idea to The Frog Prince, then minimize the number of visual elements and create more negative space to make the overall composition feel more balanced and easier on the eyes. I also added a music player bar at the bottom center of the canvas, allowing the audience to drag the mouse and interact with my artwork to enjoy a more playful and immersive experience. 

### Color Palette

| Color | HEX Code |
|---|---|
| Sky Blue | #83D5F3FF|
| Dark Pink | #F26A8DFF |
| Light Pink | #F49CBBFF |
| Yellow | #FFC857 |
| Yellow Cream | #FFF3B0 |
| Green | #5C8001 |


## 05 - 3D Modeling
<img src="images/Blender_screen.png" width="500">
I designed and modeled the carousel in Blender, while the remaining objects, such as the bear and frog were created directly in p5.js using 3D primitives and custom functions. This approach allowed me to combine 3D modeling with creative coding within a single interactive artwork.

## 06 - Libraries 
### p5.wrap

I used this library to create a unique shape for the bear then adjust the position of each point on a model according to the warp then call `distort` - the distortion effect to give the bear a soft, jelly-like appearance.

```javascript
//Create warp effect - p5.wrap
  distort = createWarp(({ glsl, millis, position }) => {
    let time = millis.div(1000);

    return glsl.vec3(
      time.add(position.y().mult(5)).sin().mult(0.05),
      time.add(position.x().mult(4)).sin().mult(0.15),
      time.add(position.z().mult(5)).sin().mult(0.05)
    );
```
After I created the distort function, then I call the warp function in the 3d obj that I uploaded before the shapes:
```javascript
function bearMove() {
    let bearY = 0;
    if (ballX >= 150) {
      bearY = sin(frameCount * 0.03) * 30;
    }

    // Bear-Center-back
    push();
    translate(0, bearY, -90);
    distort(); <--------- wrap function
    drawCuteBear();
    pop();
    resetShader();
```

### Atan2()
I randomly found this function while exploring the p5.js reference and it looks fascinating. The `atan2()` function that calculates the angle between a vector and the positive X-axis, which is particularly useful for controlling my frog's eye movements. I was especially interested in the example called "Aim," so I studied its code structure and adapted it to my artwork, allowing the frog's eyes to follow the mouse cursor interactively.
```javascript
function drawEyes(x, y) {
  let mX = mouseX - width / 2;
  let mY = mouseY - height / 2;

  let eyeAngle = atan2(mY - y, mX - x);
  push();
  translate(x, y, 0);

  //white eye
  fill(255);
  ellipsoid(90, 50, 50);

  //blackpupil
  rotateZ(eyeAngle);
  translate(25, sin(frameCount * 0.1) * 5, 20);
  fill(0);
  sphere(40);
  pop();
}
```
## 07 - Technical Challenges
### Integrating 3D Models into p5.js
One of the technical challenges I encountered was importing colored 3D models from Blender into p5.js. Although I had already applied colors to the models in Blender, the original colors did not appear when I imported them into p5.js. Instead, the models appeared completely gray. To solve this problem, I separated the 3D model into multiple parts and imported them individually into p5.js. I then used the fill() function to apply colors to each part and recreate my original color palette to control over the visual appearance of the carousel.
### Responsive Canvas
Another challenge was maintaining the composition of the artwork when the browser window was resized. Some objects changed their positions unexpectedly, so I had to adjust their coordinates according to the canvas size.
### Balancing Animation and Visual Design
My initial draft contained too many moving elements, which made the composition feel overwhelming. I decided to simplify and minimize the animation and create more negative space to make the overall experience more visually comfortable and enjoyable.

## 08 - Final Outcome
<img src="images/example%20project.gif" width="400"> <img src="images/example_project_2.gif" width="400"> <br>

## 09 - References and Credits
p5.wrap Library - https://github.com/davepagurek/p5.warp <br>
Atans - https://p5js.org/reference/p5/atan2/ <br>
Aim revised by Darren Kessner, Malay Vasa - https://p5js.org/examples/Angles-And-Motion-Aim/ <br>
Conditionals (If, Else If, Else) - Creative Coding with p5.js - https://youtu.be/btVdEgjooGE?si=wpAkw7b6y-Nvyn_A <br>
filter() - https://p5js.org/reference/p5.Image/filter/ <br>
Camera and Perspective - WebGL and p5.js Tutorial https://youtu.be/BW3D9WwalQE?si=I3dXZTxQ-8y0qyAq


