[Description](Projectile%20Movement.pdf)  
[Demo](http://mscsbend.github.io/book/projects/projectile/index.html)  
```javascript
(function(){
  window.addEventListener("load", function() {
    var canvas = document.querySelector("#game-canvas");
    context = canvas.getContext("2d");
    arrow = NSMscsBend.Arrow({context: context, background: "http://pmcdeadline2.files.wordpress.com/2014/02/minecraft-2__140227213724.jpg"});
  });
  
  document.addEventListener("keydown", function(event) {
    if(event.keyIdentifier === "Up") {
      arrow.angle += 5;
      arrow.render();
    } else if(event.keyIdentifier === "Down") {
      arrow.angle -= 5;
      arrow.render();
    } else {
      arrow.shoot({speed: 300});
    }
  });
```