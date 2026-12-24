<!DOCTYPE html>
<html lang="gu">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>J.A.R.V.I.S. AI</title>
    <style>
        body {
            background-color: #020813;
            color: #00f3ff;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
        }

        /* મુવી જેવું ફરતું ચક્ર */
        .reactor-container {
            position: relative;
            width: 260px;
            height: 260px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            -webkit-tap-highlight-color: transparent;
        }

        .ring {
            position: absolute;
            border-radius: 50%;
            border: 4px solid transparent;
        }

        .ring-1 {
            width: 250px;
            height: 250px;
            border-top: 4px solid #00f3ff;
            border-bottom: 4px solid #00f3ff;
            box-shadow: 0 0 20px #00f3ff;
            animation: spin 6s linear infinite;
        }

        .ring-2 {
            width: 200px;
            height: 200px;
            border-left: 5px dashed #0088ff;
            border-right: 5px dashed #0088ff;
            animation: spin-reverse 4s linear infinite;
        }

        .ring-3 {
            width: 150px;
            height: 150px;
            border-top: 3px solid #00f3ff;
            border-left: 3px solid #00f3ff;
            animation: spin 2.5s linear infinite;
        }

        .core {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            background: radial-gradient(circle, #00f3ff 0%, #003344 80%);
            box-shadow: 0 0 30px #00f3ff;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            color: #020813;
            font-size: 18px;
            letter-spacing: 2px;
        }

        .speaking .core {
            animation: pulse 0.5s infinite alternate;
        }

        @keyframes spin { 100% { transform: rotate(360deg); } }
        @keyframes spin-reverse { 100% { transform: rotate(-360deg); } }
        @keyframes pulse {
            0% { transform: scale(1); box-shadow: 0 0 20px #00f3ff; }
            100% { transform: scale(1.15); box-shadow: 0 0 50px #00f3ff; }
        }

        .status-box {
            margin-top: 40px;
            text-align: center;
            padding: 15px 25px;
            border: 1px solid #00f3ff55;
            background: #00f3ff11;
            border-radius: 12px;
            width: 80%;
            max-width: 350px;
        }

        #status {
            font-size: 16px;
            margin: 0;
            line-height: 1.4;
        }

        .hint {
            margin-top: 10px;
            font-size: 12px;
            color: #00f3ff88;
        }
    </style>
</head>
<body>

    <div class="reactor-container" id="reactor" onclick="startListening()">
        <div class="ring ring-1"></div>
        <div class="ring ring-2"></div>
        <div class="ring ring-3"></div>
        <div class="core">JARVIS</div>
    </div>

    <div class="status-box">
        <p id="status">ચક્ર પર ટચ કરો અને બોલો...</p>
        <div class="hint">કમાન્ડ: "Time", "YouTube", "Google", "Search [કંઈપણ]"</div>
    </div>

    <script>
        const statusText = document.getElementById('status');
        const reactor = document.getElementById('reactor');

        function speak(text) {
            statusText.innerText = "Jarvis: " + text;
            const utterance = new SpeechSynthesisUtterance(text);
            utterance.lang = 'en-IN';
            utterance.onstart = () => reactor.classList.add('speaking');
            utterance.onend = () => reactor.classList.remove('speaking');
            window.speechSynthesis.speak(utterance);
        }

        const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
        const recognition = new SpeechRecognition();
        recognition.lang = 'en-IN';

        function startListening() {
            try {
                recognition.start();
                statusText.innerText = "સાંભળી રહ્યો છું... બોલો";
            } catch (e) {
                statusText.innerText = "માઈક ચાલુ છે, બોલો...";
            }
        }

        recognition.onresult = function(event) {
            const command = event.results[0][0].transcript.toLowerCase();
            statusText.innerText = "તમે: " + command;

            if (command.includes('hello') || command.includes('hi')) {
                speak("Hello Boss! How can I assist you?");
            } 
            else if (command.includes('time')) {
                const now = new Date();
                const time = now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
                speak("The time is " + time);
            } 
            else if (command.includes('youtube')) {
                speak("Opening YouTube");
                window.open("https://youtube.com", "_blank");
            } 
            else if (command.includes('google')) {
                speak("Opening Google");
                window.open("https://google.com", "_blank");
            }
            else if (command.includes('search')) {
                const query = command.replace('search', '').trim();
                speak("Searching for " + query);
                window.open("https://google.com" + encodeURIComponent(query), "_blank");
            }
            else {
                speak("Sorry Boss, I didn't catch that.");
            }
        };

        recognition.onerror = function(event) {
            if (event.error === 'not-allowed') {
                statusText.innerText = "માઈક પરમિશન બંધ છે! નીચે વાંચો.";
            } else {
                statusText.innerText = "અવાજ સંભળાયો નહીં, ચક્ર પર ફરી ટચ કરો.";
            }
        };
    </script>
</body>
</html>

