# beka-ai
# Бека ИИ Продвинутый чат-бот в стиле ChatGPT с режимом разработчика и честными ответами.
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Бека ИИ — Твой продвинутый помощник</title>
  <style>
    body {
      font-family: 'Inter', sans-serif;
      background: #f7f7f7;
      color: #333;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 20px;
      margin: 0;
      min-height: 100vh;
    }
    h1 {
      color: #1a1a1a;
      font-size: 28px;
      margin-bottom: 20px;
    }
    #chat-container {
      background: #fff;
      border-radius: 10px;
      padding: 20px;
      width: 100%;
      max-width: 600px;
      height: 70vh;
      overflow-y: auto;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
      margin-bottom: 20px;
      scroll-behavior: smooth;
    }
    #input-container {
      display: flex;
      gap: 10px;
      width: 100%;
      max-width: 600px;
    }
    input {
      padding: 10px;
      width: 100%;
      border-radius: 5px;
      border: 1px solid #ccc;
      font-size: 16px;
      outline: none;
    }
    button {
      padding: 10px 20px;
      border-radius: 5px;
      border: none;
      font-size: 16px;
      cursor: pointer;
      background: #1a1a1a;
      color: #fff;
      transition: background 0.3s;
    }
    button:hover {
      background: #333;
    }
    .msg {
      margin: 10px 0;
      padding: 10px;
      border-radius: 5px;
      animation: fadeIn 0.3s;
    }
    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }
    .bot {
      background: #e6e6e6;
      color: #1a1a1a;
    }
    .user {
      background: #1a1a1a;
      color: #fff;
      text-align: right;
    }
    .dev-mode {
      background: #ff99ff;
      color: #330033;
      font-weight: bold;
    }
    .dark-mode body {
      background: #121212;
      color: #f1f1f1;
    }
    .dark-mode #chat-container {
      background: #1e1e1e;
      color: #f1f1f1;
    }
    .dark-mode .msg.bot {
      background: #333;
      color: #f1f1f1;
    }
    .dark-mode .msg.user {
      background: #444;
      color: #f1f1f1;
    }
  </style>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500&display=swap" rel="stylesheet">
</head>
<body>
  <h1>🤖 Бека ИИ — Твой помощник</h1>
  <div id="chat-container"></div>
  <div id="input-container">
    <input id="input" placeholder="Спроси меня о чём угодно...">
    <button id="send">Отправить</button>
    <button id="clear">Очистить</button>
    <button id="help">Помощь</button>
    <button id="restart">Перезапустить</button>
    <button id="theme-toggle">Тёмная тема</button>
  </div>
  <script>
    const chat = document.getElementById('chat-container');
    const input = document.getElementById('input');
    const send = document.getElementById('send');
    const clear = document.getElementById('clear');
    const help = document.getElementById('help');
    const restart = document.getElementById('restart');
    const themeToggle = document.getElementById('theme-toggle');
    let devMode = false;
    const devPassword = 'legendarytriosuleimenbekanurali090429nuralisilaayanmogila2010sila2009mogila';

    function addMessage(from, text, cls) {
      const div = document.createElement('div');
      div.className = 'msg ' + cls;
      div.innerHTML = `<strong>${from}:</strong> ${text}`;
      chat.appendChild(div);
      chat.scrollTop = chat.scrollHeight;
    }

    function respond(msg) {
      let reply = "Я пока не знаю, как на это ответить. 😅";
      const lower = msg.toLowerCase();
      if (lower.includes(devPassword)) {
        devMode = true;
        reply = "Йо, брат! Режим разработчика активирован. Что хочешь замуть? 😎";
        addMessage('Бека ИИ', reply, 'dev-mode');
        return;
      }
      if (devMode) {
        const devResponses = {
          привет: ['Йо, брат! Как дела у главного кодера? 😎', 'Здорово, босс! Что замышляешь? 🔥'],
          как дела: ['Всё огонь, брат! А у тебя? 💪', 'Я на максималках, а ты как? 😏'],
          время: [`Сейчас ${new Date().toLocaleTimeString('ru-RU', { timeZone: 'Asia/Almaty' })}. Время кодить! ⏰`, `Время: ${new Date().toLocaleTimeString('ru-RU', { timeZone: 'Asia/Almaty' })}. Что творишь?`],
          анекдот: ['Почему программист предпочитает тёмную тему? Светлый режим напоминает о счёте за свет! 😂', 'Кодер заходит в бар и говорит: "Синтаксис без ошибок!" Бармен: "Похер, наливаю!" 😜'],
          код: ['Вот тебе HTML: <pre>&lt;div&gt;Йо, брат!&lt;/div&gt;</pre> Ещё пример?', 'Код — это магия. Что создаём? 💻']
        };
        for (const [key, options] of Object.entries(devResponses)) {
          if (lower.includes(key)) {
            reply = options[Math.floor(Math.random() * options.length)];
            break;
          }
        }
        if (!reply) reply = `Йо, "${msg}" звучит как вызов! 😎 Расскажи, что задумал, брат?`;
        addMessage('Бека ИИ', reply, 'dev-mode');
      } else {
        const responses = {
          привет: ['Привет! Чем могу помочь сегодня? 😊', 'Здравствуй! Что тебя интересует? 🌟'],
          как дела: ['У меня всё отлично, спасибо! А у тебя? 😄', 'Я в порядке, а ты как? 😊'],
          время: [`Сейчас ${new Date().toLocaleTimeString('ru-RU', { timeZone: 'Asia/Almaty' })}. Что планируешь? ⏰`, `Время: ${new Date().toLocaleTimeString('ru-RU', { timeZone: 'Asia/Almaty' })}. Хочешь дату?`],
          анекдот: ['Почему программисты любят тёмный режим? Потому что свет притягивает багов! 😂', 'Что сказал программист жене? "Ты — мой CSS, без тебя всё ломается!" 😄'],
          код: ['Вот HTML: <pre>&lt;div&gt;Привет!&lt;/div&gt;</pre> Нужен ещё пример? 💻', 'Код — это сила! Что хочешь создать? 😎']
        };
        for (const [key, options] of Object.entries(responses)) {
          if (lower.includes(key)) {
            reply = options[Math.floor(Math.random() * options.length)];
            break;
          }
        }
        if (!reply) reply = `Хм, "${msg}" — интересный вопрос! Расскажи побольше? 🤓`;
        addMessage('Бека ИИ', reply, 'bot');
      }
    }

    send.addEventListener('click', () => {
      const msg = input.value.trim();
      if (msg) {
        addMessage('Ты', msg, 'user');
        respond(msg);
        input.value = '';
      }
    });

    clear.addEventListener('click', () => {
      chat.innerHTML = '';
      devMode = false;
    });

    help.addEventListener('click', () => {
      addMessage('Бека ИИ', 'Я могу ответить на всё! Спроси про время, анекдоты, код или даже смысл жизни! 😎', 'bot');
    });

    restart.addEventListener('click', () => {
      location.reload();
    });

    themeToggle.addEventListener('click', () => {
      document.body.classList.toggle('dark-mode');
      themeToggle.textContent = document.body.classList.contains('dark-mode') ? 'Светлая тема' : 'Тёмная тема';
    });

    input.addEventListener('keypress', (e) => {
      if (e.key === 'Enter') {
        send.click();
      }
    });
  </script>
</body>
</html>
