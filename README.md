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
<img src="Inspiration.png" width="300"> 
1st Draft: <br>
I want play around with the colorful color pallet with the background that feel like a ball pit or ball house, with lots of balls moving left to right and up and down. create more natural movement and physics. <br>

________________________
<img src="Inspiration_2.png" width="300"> 
2nd Draft: <br>
I felt overwhelmed by my first draft because there was too much movement happening all around the carousel. Therefore, I tried to minimize the number of visual elements and create more negative space to make the overall composition feel more balanced and easier on the eyes.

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

## 06 - Libraries 
### p5.wrap

I used this function to create a unique shape for the bear. I used the distortion effect to give the bear a soft, jelly-like appearance.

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

###
```javascript
async function setup() {
  carousel = await loadModel("assets/carousel_base-1.obj", true);
  carouselCircleTop = await loadModel("assets/carousal-circle-up.obj", true);
  carouselCircleDown = await loadModel("assets/carousal-circle-down.obj", true);
  carouselTopBase = await loadModel("assets/carousal-top-base.obj", true);
  carouselTop = await loadModel("assets/carousal-circle-top.obj", true);
  song = await loadSound("assets/happy-background-music.mp3", true);
  coin = await loadModel("assets/CROWN_COIN.obj", true)
  crown = await loadModel("assets/crown_small.obj", true)
```

###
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

## 08 - Final Outcome
<img src="example_project.gif" width="400"> <img src="example_project_2.gif" width="400">

## 09 - References and Credits
p5.wrap Library - https://github.com/davepagurek/p5.warp <br>
Atans - https://p5js.org/reference/p5/atan2/ <br>
Conditionals (If, Else If, Else) - Creative Coding with p5.js - https://youtu.be/btVdEgjooGE?si=wpAkw7b6y-Nvyn_A <br>
filter() - https://p5js.org/reference/p5.Image/filter/ <br>
Camera and Perspective - WebGL and p5.js Tutorial https://youtu.be/BW3D9WwalQE?si=I3dXZTxQ-8y0qyAq


