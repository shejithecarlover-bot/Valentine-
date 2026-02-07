<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Be My Valentine?</title>  
    <style>  
        body {  
            display: flex;  
            flex-direction: column;  
            align-items: center;  
            justify-content: center;  
            height: 100vh;  
            margin: 0;  
            background: radial-gradient(circle, #ffe4e1, #ffb3c1);  
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;  
            overflow: hidden;  
        }  
  
        h1 {  
            color: #d02050;  
            font-size: clamp(2rem, 8vw, 3.5rem);  
            text-shadow: 2px 2px white;  
            text-align: center;  
            z-index: 2;  
        }  
  
        .container {  
            text-align: center;  
            z-index: 2;  
            background: rgba(255, 255, 255, 0.3);  
            padding: 40px;  
            border-radius: 20px;  
            backdrop-filter: blur(5px);  
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);  
        }  
  
        .buttons {  
            margin-top: 30px;  
            display: flex;  
            justify-content: center;  
            gap: 20px;  
            align-items: center;  
            min-height: 100px;  
        }  
  
        button {  
            padding: 15px 30px;  
            font-size: 1.2rem;  
            cursor: pointer;  
            border: none;  
            border-radius: 50px;  
            font-weight: bold;  
            transition: all 0.2s ease-in-out;  
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);  
        }  
  
        #yesBtn {  
            background-color: #ff4d6d;  
            color: white;  
        }  
  
        #yesBtn:hover {  
            transform: scale(1.1);  
            background-color: #ff758f;  
        }  
  
        #noBtn {  
            background-color: #808080;  
            color: white;  
            white-space: nowrap;  
        }  
  
        .success-msg {  
            display: none;  
            color: #d02050;  
            font-size: 2.5rem;  
            font-weight: bold;  
            text-align: center;  
            animation: heartBeat 1.2s infinite;  
        }  
  
        @keyframes heartBeat {  
            0% { transform: scale(1); }  
            50% { transform: scale(1.1); }  
            100% { transform: scale(1); }  
        }  
  
        /* Floating background hearts */  
        .heart {  
            position: absolute;  
            color: rgba(255, 77, 109, 0.2);  
            font-size: 20px;  
            user-select: none;  
            pointer-events: none;  
            animation: float 5s linear infinite;  
        }  
  
        @keyframes float {  
            0% { transform: translateY(100vh) rotate(0deg); opacity: 1; }  
            100% { transform: translateY(-10vh) rotate(360deg); opacity: 0; }  
        }  
    </style>  
</head>  
<body>  
  
    <div class="container" id="main-content">  
        <h1>Will you be my Valentine? ❤️</h1>  
        <div class="buttons">  
            <button id="yesBtn" onclick="celebrate()">Yes!</button>  
            <button id="noBtn" onmouseover="moveButton()" ontouchstart="moveButton()">No</button>  
        </div>  
    </div>  
  
    <div id="celebration" class="success-msg">  
        YAY! See you on the 14th! 🥰🌹  
    </div>  
  
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>  
    <script>  
        const noBtn = document.getElementById('noBtn');  
        const yesBtn = document.getElementById('yesBtn');  
        const mainContent = document.getElementById('main-content');  
        const celebration = document.getElementById('celebration');  
          
        let yesSize = 1.2;  
  
        function moveButton() {  
            // Move No Button  
            const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);  
            const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);  
            noBtn.style.position = 'fixed';  
            noBtn.style.left = x + 'px';  
            noBtn.style.top = y + 'px';  
  
            // Make Yes Button grow!  
            yesSize += 0.2;  
            yesBtn.style.transform = `scale(${yesSize})`;  
        }  
  
        function celebrate() {  
            mainContent.style.display = 'none';  
            celebration.style.display = 'block';  
            document.body.style.background = '#ffb3c1';  
              
            // Fancy Confetti Cannon  
            var duration = 3 * 1000;  
            var end = Date.now() + duration;  
  
            (function frame() {  
                confetti({  
                    particleCount: 3,  
                    angle: 60,  
                    spread: 55,  
                    origin: { x: 0 },  
                    colors: ['#ff4d6d', '#ffffff', '#ff758f']  
                });  
                confetti({  
                    particleCount: 3,  
                    angle: 120,  
                    spread: 55,  
                    origin: { x: 1 },  
                    colors: ['#ff4d6d', '#ffffff', '#ff758f']  
                });  
  
                if (Date.now() < end) {  
                    requestAnimationFrame(frame);  
                }  
            }());  
        }  
  
        // Generate decorative floating hearts  
        setInterval(() => {  
            const heart = document.createElement('div');  
            heart.classList.add('heart');  
            heart.innerHTML = '❤️';  
            heart.style.left = Math.random() * 100 + 'vw';  
            heart.style.animationDuration = (Math.random() * 3 + 2) + 's';  
            document.body.appendChild(heart);  
            setTimeout(() => heart.remove(), 5000);  
        }, 300);  
    </script>  
</body>  
</html>  
