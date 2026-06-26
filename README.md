# Giorgi-peradze3.github.io
special one
<html lang="ka">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>გასაცნობი წერილი</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-content: center;
            align-items: center;
            height: 100vh;
            background-color: #ffe6e6;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            text-align: center;
            flex-direction: column;
            overflow: hidden;
        }

        .container {
            background-color: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            position: relative;
            max-width: 400px;
            width: 90%;
        }

        h1 {
            color: #ff4d6d;
            font-size: 24px;
            margin-bottom: 30px;
        }

        .gif-container {
            font-size: 50px;
            margin-bottom: 20px;
        }

        .buttons {
            display: flex;
            justify-content: center;
            gap: 20px;
            height: 50px;
            position: relative;
        }

        button {
            padding: 12px 30px;
            font-size: 18px;
            font-weight: bold;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: transform 0.2s;
        }

        #yesBtn {
            background-color: #ff4d6d;
            color: white;
        }

        #yesBtn:hover {
            transform: scale(1.1);
        }

        #noBtn {
            background-color: #777;
            color: white;
            position: absolute;
        }
    </style>
</head>
<body>

    <div class="container">
        <div class="gif-container">💖🌸</div>
        <h1 id="question">გაცნობა შეიძლება??</h1>
        
        <div class="buttons" id="btnContainer">
            <button id="yesBtn" onclick="celebrate()">კი</button>
            <button id="noBtn" onmouseover="moveButton()">არა</button>
        </div>
    </div>

    <script>
        function moveButton() {
            const noBtn = document.getElementById('noBtn');
            const container = document.querySelector('.container');
            
            
            const containerRect = container.getBoundingClientRect();
            const btnWidth = noBtn.offsetWidth;
            const btnHeight = noBtn.offsetHeight;

            
            const maxX = containerRect.width - btnWidth - 40;
            const maxY = containerRect.height - btnHeight - 100;

            
            const randomX = Math.floor(Math.random() * maxX) - (maxX / 2);
            const randomY = Math.floor(Math.random() * maxY) + 20;

            noBtn.style.left = randomX + 'px';
            noBtn.style.top = randomY + 'px';
        }

        function celebrate() {
            document.getElementById('question').innerText = "ურაა! შევთანხმდით! 🥰✨";
            document.querySelector('.gif-container').innerText = "🎉🥳💝";
            document.getElementById('noBtn').style.display = 'none';
            document.getElementById('yesBtn').style.transform = 'scale(1.2)';
            document.getElementById('yesBtn').disabled = true;
        }
    </script>

</body>
</html>
