# jessde.github.io
CV/Portfolio
<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Мой PDF</title>
  <style>
    html,body { height:100%; margin:0; }
    .viewer { width:100%; height:100vh; border:0; }
    .no-view { display:flex; align-items:center; justify-content:center; height:100vh; font-family:Arial, sans-serif; }
    a.button { background:#0366d6; color:#fff; padding:.6rem 1rem; text-decoration:none; border-radius:6px; }
  </style>
</head>
<body>
  <!-- Основной просмотрщик: iframe -->
  <iframe class="viewer" src="myfile.pdf"></iframe>

  <!-- Фоллбек (если браузер не умеет показывать PDF inline) -->
  <noscript>
    <div class="no-view">
      <div>
        <p>Ваш браузер не поддерживает встраивание PDF. <a class="button" href="myfile.pdf" target="_blank" rel="noopener">Открыть PDF в новой вкладке</a></p>
      </div>
    </div>
  </noscript>
</body>
</html>
