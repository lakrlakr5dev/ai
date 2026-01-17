[online_viewer_net (3).htm](https://github.com/user-attachments/files/24686149/online_viewer_net.3.htm)
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <title>LAKR AI | Nadir'in Eseri</title>
    <style>
        body { 
            background: #0a0a00; color: #ffcc00; font-family: 'Segoe UI', sans-serif; 
            display: flex; justify-content: center; align-items: center; height: 100vh; margin: 0; 
        }
        .container { 
            width: 420px; height: 620px; background: #111100; border: 2px solid #ffcc00; 
            border-radius: 20px; display: flex; flex-direction: column; overflow: hidden;
            box-shadow: 0 0 30px rgba(255, 204, 0, 0.2);
        }
        .header { text-align: center; padding: 20px; font-size: 24px; font-weight: bold; letter-spacing: 5px; border-bottom: 1px solid #332b00; text-transform: uppercase; }
        #chat { flex: 1; padding: 20px; overflow-y: auto; display: flex; flex-direction: column; gap: 15px; scroll-behavior: smooth; }
        .msg { padding: 12px 16px; border-radius: 12px; max-width: 85%; line-height: 1.5; font-size: 15px; animation: fadeIn 0.3s ease; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(5px); } to { opacity: 1; transform: translateY(0); } }
        .user { background: #ffcc00; color: #000; align-self: flex-end; font-weight: bold; border-bottom-right-radius: 2px; }
        .bot { background: #1a1a00; border-left: 4px solid #ffcc00; align-self: flex-start; color: #fff; border-bottom-left-radius: 2px; }
        .input-box { display: flex; padding: 20px; background: #151500; gap: 10px; border-top: 1px solid #332b00; }
        input { flex: 1; background: #000; border: 1px solid #332b00; color: #ffcc00; padding: 12px; border-radius: 8px; outline: none; font-size: 14px; }
        button { background: #ffcc00; border: none; padding: 10px 20px; font-weight: bold; cursor: pointer; border-radius: 8px; }
    </style>
</head>
<body>

<div class="container">
    <div class="header">LAKR AI</div>
    <div id="chat">
        <div class="msg bot">Bağlantı başarılı. Nadir'in sistemleri aktif. Ne öğrenmek istersin?</div>
    </div>
    <div class="input-box">
        <input type="text" id="userInput" placeholder="Sorunu buraya yaz..." autocomplete="off">
        <button onclick="ask()">GÖNDER</button>
    </div>
</div>

<script>
    const library = {
        // YAPIMCI BİLGİSİ
        "kim yaptı": "Beni Nadir yaptı.",
        "yapımcın": "Beni Nadir yaptı.",
        "sahibin": "Sahibim ve yaratıcım Nadir'dir.",
        "nadir": "Nadir benim yaratıcım. Onun talimatları doğrultusunda çalışıyorum.",
        
        // Osmanlı & Element & Bilgi
        "osmanlı": "1299'da kurulan, üç kıtada adaletle hüküm süren ulu imparatorluk.",
        "fatih": "1453'te İstanbul'u fetheden büyük sultan Mehmet Han.",
        "altın": "Atom numarası 79 olan değerli metal.",
        "merhaba": "Selam. Nadir'in asistanı görev başında.",
        "nasılsın": "Sistemlerim stabil, görev için hazırım."
    };

    function speak(text) {
        window.speechSynthesis.cancel();
        const msg = new SpeechSynthesisUtterance(text);
        msg.lang = 'tr-TR';
        msg.rate = 0.95;
        window.speechSynthesis.speak(msg);
    }

    function ask() {
        const input = document.getElementById('userInput');
        const chat = document.getElementById('chat');
        const raw = input.value.trim();
        const val = raw.toLowerCase();
        
        if(!raw) return;

        chat.innerHTML += `<div class="msg user">${raw}</div>`;
        input.value = "";
        
        setTimeout(() => {
            let reply = "Bu veri tabanımda mevcut değil.";

            const isMath = /^[\d\s\+\-\*\/\(\)\.]+$/.test(raw);
            if (isMath && /[\+\-\*\/]/.test(raw)) {
                try {
                    reply = `Sonuç: ${eval(raw.replace(/[^-()\d/*+.]/g, ''))}`;
                } catch { reply = "Hatalı işlem."; }
            } else {
                for (let key in library) {
                    if (val.includes(key)) {
                        reply = library[key];
                        break;
                    }
                }
            }

            chat.innerHTML += `<div class="msg bot">${reply}</div>`;
            speak(reply);
            chat.scrollTop = chat.scrollHeight;
        }, 400);
    }

    document.getElementById('userInput').addEventListener('keypress', (e) => { if(e.key === 'Enter') ask(); });
</script>
</body>
</html>
