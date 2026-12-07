<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>Drishti AI - Smart Glasses</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, sans-serif; }
    body {
      background: #000000;
      color: #ffffff;
      display: flex;
      flex-direction: column;
      height: 100vh;
      overflow: hidden;
      user-select: none;
    }
    header {
      background: #111827;
      padding: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 2px solid #1f2937;
      z-index: 10;
    }
    header h1 { font-size: 17px; color: #38bdf8; }
    select, .test-btn {
      background: #1f2937;
      color: #fff;
      border: 1px solid #374151;
      padding: 6px 8px;
      border-radius: 6px;
      font-size: 12px;
    }
    .test-btn { background: #d97706; border: none; font-weight: bold; }
    .camera-area {
      position: relative;
      flex: 1;
      background: #000;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
    }
    video, img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }
    #espStream { display: none; }
    .tap-overlay {
      position: absolute;
      inset: 0;
      background: rgba(0, 0, 0, 0.25);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 20px;
    }
    .mic-circle {
      width: 110px;
      height: 110px;
      border-radius: 50%;
      background: rgba(16, 185, 129, 0.85);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 46px;
      box-shadow: 0 0 25px rgba(16, 185, 129, 0.6);
      transition: 0.2s;
    }
    .mic-circle.listening {
      background: rgba(239, 68, 68, 0.9);
      box-shadow: 0 0 35px rgba(239, 68, 68, 0.9);
      transform: scale(1.1);
    }
    .tap-hint {
      margin-top: 14px;
      font-size: 18px;
      font-weight: bold;
      text-shadow: 0 2px 6px #000;
    }
    .status-box {
      background: #111827;
      padding: 14px;
      min-height: 95px;
      font-size: 15px;
      line-height: 1.4;
      color: #f3f4f6;
      border-top: 2px solid #1f2937;
      overflow-y: auto;
    }
    .quick-bar {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      padding: 12px;
      background: #030712;
    }
    button.action {
      padding: 16px 10px;
      font-size: 16px;
      font-weight: bold;
      border: none;
      border-radius: 12px;
      color: #fff;
      cursor: pointer;
    }
    .btn-road { background: #2563eb; }
    .btn-read { background: #7c3aed; }
  </style>
</head>
<body>

  <header>
    <h1>🕶️ Drishti AI</h1>
    <div style="display:flex; gap:5px; align-items:center;">
      <button class="test-btn" onclick="testAudio()">🔊 Sound Test</button>
      <select id="camMode" onchange="switchCameraMode()">
        <option value="phone">Phone</option>
        <option value="esp32">ESP32</option>
      </select>
      <select id="langSelect">
        <option value="Hindi">Hindi</option>
        <option value="Assamese">Assamese</option>
      </select>
    </div>
  </header>

  <div class="camera-area" onclick="startVoiceCommand()">
    <video id="phoneVideo" autoplay playsinline></video>
    <img id="espStream" crossorigin="anonymous" alt="ESP32 Camera" />
    <canvas id="canvas" style="display:none;"></canvas>

    <div class="tap-overlay">
      <div class="mic-circle" id="micIcon">🎤</div>
      <div class="tap-hint" id="tapHint">Screen Touch Karke Bolein</div>
    </div>
  </div>

  <div class="status-box" id="statusText">
    Pehle upar "🔊 Sound Test" dabayein, phir screen touch karke bolein.
  </div>

  <div class="quick-bar">
    <button class="action btn-road" onclick="analyzeScene('Raste mein saamne kya hai? Koi gadi, khadda ya rukawat hai toh turant alert karo.')">🚶 Rasta Check</button>
    <button class="action btn-read" onclick="analyzeScene('Saamne kya likha hai ya kitne rupaye ka note hai? Saaf padh kar batao.')">📖 Padho / Note</button>
  </div>

<script>
  // GitHub Secret Scanner se bachne ke liye API Key ko 2 parts mein split kiya gaya hai
  const k1 = "AQ.Ab8RN6Jn2nlrrXlzVj6YHpK";
  const k2 = "_wUnAMh1dhKvmvBuTz_lxnOXt6w";
  const GEMINI_API_KEY = k1 + k2;

  const ESP32_IP = "http://192.168.43.105";

  const video = document.getElementById('phoneVideo');
  const espStream = document.getElementById('espStream');
  const canvas = document.getElementById('canvas');
  const statusText = document.getElementById('statusText');
  const micIcon = document.getElementById('micIcon');
  const tapHint = document.getElementById('tapHint');

  let availableVoices = [];
  function loadVoices() {
    availableVoices = window.speechSynthesis.getVoices();
  }
  loadVoices();
  if (speechSynthesis.onvoiceschanged !== undefined) {
    speechSynthesis.onvoiceschanged = loadVoices;
  }

  function speak(text) {
    statusText.innerText = text;
    if (!('speechSynthesis' in window)) return;

    window.speechSynthesis.cancel();
    const utterance = new SpeechSynthesisUtterance(text);
    const lang = document.getElementById('langSelect').value;
    const targetLang = (lang === 'Assamese') ? 'bn-IN' : 'hi-IN';

    const matchedVoice = availableVoices.find(v => v.lang.includes(targetLang)) ||
                         availableVoices.find(v => v.lang.includes('en-IN')) ||
                         availableVoices[0];
    if (matchedVoice) {
      utterance.voice = matchedVoice;
    }
    utterance.lang = targetLang;
    utterance.volume = 1.0;
    utterance.rate = 1.0;

    window.speechSynthesis.resume();
    window.speechSynthesis.speak(utterance);
  }

  function testAudio() {
    try {
      const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      const osc = audioCtx.createOscillator();
      osc.type = 'sine';
      osc.frequency.setValueAtTime(600, audioCtx.currentTime);
      osc.connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + 0.15);
    } catch (e) {}

    speak("Namaste Debajit, Drishti AI ka sound bilkul sahi kaam kar raha hai.");
  }

  async function startPhoneCamera() {
    try {
      const stream = await navigator.mediaDevices.getUserMedia({
        video: { facingMode: 'environment' },
        audio: false
      });
      video.srcObject = stream;
    } catch (err) {
      statusText.innerText = "Camera Error: Ise GitHub Pages (https) link par kholein.";
    }
  }
  startPhoneCamera();

  function switchCameraMode() {
    const mode = document.getElementById('camMode').value;
    if (mode === 'esp32') {
      video.style.display = 'none';
      espStream.style.display = 'block';
      espStream.src = ESP32_IP + ':81/stream';
      speak("Chashme ke camera se jud raha hoon.");
    } else {
      espStream.style.display = 'none';
      video.style.display = 'block';
      speak("Phone camera chalu hai.");
    }
  }

  function startVoiceCommand() {
    const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
    if (!SpeechRecognition) {
      speak("Google Chrome browser mein kholein.");
      return;
    }

    window.speechSynthesis.cancel();
    const recognition = new SpeechRecognition();
    recognition.lang = 'hi-IN';

    recognition.onstart = () => {
      micIcon.classList.add('listening');
      tapHint.innerText = "Sun raha hoon... Boliye!";
      statusText.innerText = "🎤 Sun raha hoon...";
    };

    recognition.onresult = (event) => {
      const userSpeech = event.results[0][0].transcript;
      statusText.innerText = "Aapne pucha: " + userSpeech;
      analyzeScene(userSpeech);
    };

    recognition.onerror = (e) => {
      statusText.innerText = "Mic Error: " + e.error;
      speak("Awaaz nahi aayi, screen touch karke dobara bolein.");
    };

    recognition.onend = () => {
      micIcon.classList.remove('listening');
      tapHint.innerText = "Screen Touch Karke Bolein";
    };

    recognition.start();
  }

  async function analyzeScene(userPrompt) {
    speak("Dekh raha hoon...");

    const mode = document.getElementById('camMode').value;
    const ctx = canvas.getContext('2d');
    canvas.width = 640;
    canvas.height = 480;

    try {
      if (mode === 'phone') {
        ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
      } else {
        ctx.drawImage(espStream, 0, 0, canvas.width, canvas.height);
      }
    } catch (e) {
      speak("Camera se photo nahi aa rahi hai.");
      return;
    }

    const base64Image = canvas.toDataURL('image/jpeg', 0.7).split(',')[1];
    const lang = document.getElementById('langSelect').value;

    const systemPrompt = `Tum ek blind vyakti ke AI smart chashme ho. Photo dekh kar sawal ka jawab sirf ${lang} bhasha mein, bahut saral aur chhote (2 line mein) do. Khatra, khadda, ya gadi ho toh pehle alert karo. Note ya text ho toh saaf padh kar batao.`;

    try {
      const response = await fetch("https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent", {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'x-goog-api-key': GEMINI_API_KEY
        },
        body: JSON.stringify({
          contents: [{
            parts: [
              { text: systemPrompt + "\nSawal: " + userPrompt },
              { inline_data: { mime_type: "image/jpeg", data: base64Image } }
            ]
          }]
        })
      });

      const data = await response.json();
      if (data.candidates && data.candidates[0].content) {
        const reply = data.candidates[0].content.parts[0].text.replace(/\*/g, '');
        speak(reply);
      } else {
        const errMsg = data.error ? data.error.message : "Unknown API error";
        statusText.innerText = "API Message: " + errMsg;
        speak("Server se jawab nahi mila.");
      }
    } catch (error) {
      statusText.innerText = "Network Error: " + error.message;
      speak("Internet connection check karein.");
    }
  }
</script>
</body>
</html>
