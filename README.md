<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Birthday Card 🎉</title>

<style>
    body {
        margin: 0;
        font-family: Arial, sans-serif;
        overflow: hidden;
        background: linear-gradient(135deg, #ff9a9e, #fad0c4);
    }

    .card {
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        background: white;
        padding: 20px;
        border-radius: 15px;
        text-align: center;
        width: 320px;
        box-shadow: 0 10px 25px rgba(0,0,0,0.2);
        z-index: 2;
    }

    h1 {
        color: #ff4081;
    }

    input {
        padding: 8px;
        width: 80%;
        margin-top: 10px;
    }

    button {
        margin-top: 10px;
        padding: 10px;
        background: #ff4081;
        color: white;
        border: none;
        cursor: pointer;
        border-radius: 5px;
    }

    video {
        width: 100%;
        margin-top: 10px;
        border-radius: 10px;
    }

    /* 🎈 Balloons */
    .balloon {
        position: absolute;
        bottom: -150px;
        width: 40px;
        height: 50px;
        border-radius: 50%;
        animation: float 10s infinite;
    }

    @keyframes float {
        0% { transform: translateY(0); }
        100% { transform: translateY(-120vh); }
    }

    /* 🎊 Confetti */
    .confetti {
        position: absolute;
        width: 8px;
        height: 8px;
        background: red;
        top: 0;
        animation: fall 5s linear infinite;
    }

    @keyframes fall {
        0% { transform: translateY(0); }
        100% { transform: translateY(100vh); }
    }

</style>
</head>

<body>

<!-- 🎊 Confetti -->
<script>
for(let i=0; i<40; i++){
    let conf = document.createElement("div");
    conf.className = "confetti";
    conf.style.left = Math.random()*100 + "vw";
    conf.style.background = ["red","yellow","blue","green","pink"][Math.floor(Math.random()*5)];
    conf.style.animationDuration = (3 + Math.random()*3) + "s";
    document.body.appendChild(conf);
}
</script>

<!-- 🎈 Balloons -->
<script>
for(let i=0; i<10; i++){
    let bal = document.createElement("div");
    bal.className = "balloon";
    bal.style.left = Math.random()*100 + "vw";
    bal.style.background = ["#ff4081","#ff9800","#4caf50","#2196f3","#9c27b0"][Math.floor(Math.random()*5)];
    bal.style.animationDuration = (6 + Math.random()*5) + "s";
    document.body.appendChild(bal);
}
</script>

<!-- 🎂 Card -->
<div class="card">
    <h1 id="title">🎉 Happy Birthday 🎂</h1>

    <input type="text" id="nameInput" placeholder="Enter Name">
    <button onclick="setName()">✨ Personalize</button>

    <p id="message">Wishing you happiness and success 💖</p>

    <video controls>
        <source src="birthday.mp4" type="video/mp4">
    </video>
</div>

<script>
function setName(){
    let name = document.getElementById("nameInput").value;
    if(name){
        document.getElementById("title").innerText = "🎉 Happy Birthday " + name + " 🎂";
        document.getElementById("message").innerText = "Dear " + name + ", may your life be full of joy and success!";
    }
}
</script>

</body>
</html>
