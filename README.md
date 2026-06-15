<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Snake Game</title>
<style>
body{
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    background:#111;
    margin:0;
}
canvas{
    border:3px solid #0f0;
}
</style>
</head>
<body>

<canvas id="game" width="400" height="400"></canvas>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const size = 20;
let snake = [{x:10,y:10}];
let food = {x:5,y:5};
let dx = 1;
let dy = 0;

function draw(){
    ctx.fillStyle = "#000";
    ctx.fillRect(0,0,400,400);

    ctx.fillStyle = "red";
    ctx.fillRect(food.x*size, food.y*size, size, size);

    ctx.fillStyle = "lime";
    snake.forEach(part=>{
        ctx.fillRect(part.x*size, part.y*size, size, size);
    });
}

function update(){
    const head = {
        x: snake[0].x + dx,
        y: snake[0].y + dy
    };

    if(head.x<0 || head.x>=20 || head.y<0 || head.y>=20){
        alert("Game Over");
        location.reload();
    }

    snake.unshift(head);

    if(head.x===food.x && head.y===food.y){
        food = {
            x: Math.floor(Math.random()*20),
            y: Math.floor(Math.random()*20)
        };
    }else{
        snake.pop();
    }

    draw();
}

document.addEventListener("keydown", e=>{
    if(e.key==="ArrowUp" && dy===0){dx=0;dy=-1;}
    if(e.key==="ArrowDown" && dy===0){dx=0;dy=1;}
    if(e.key==="ArrowLeft" && dx===0){dx=-1;dy=0;}
    if(e.key==="ArrowRight" && dx===0){dx=1;dy=0;}
});

setInterval(update, 120);
draw();
</script>

</body>
</html>
