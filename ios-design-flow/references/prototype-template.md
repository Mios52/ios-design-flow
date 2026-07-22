# HTML-прототип: требования и заготовка

Кликабельный прототип, где каждая кнопка ведёт на конкретный экран, а переход
подписан — чтобы разработчик видел логику навигации.

## Требования
- Один HTML-файл, без внешних зависимостей (или только CDN).
- Каждый экран — секция; активна одна за раз.
- Кнопки переключают экраны; у каждой кнопки видно, куда она ведёт
  (подпись/подсказка с именем целевого экрана).
- Рамка «телефона» с safe area, чтобы читалось как iOS-экран.
- Экраны и переходы — строго из карты фазы 2, ничего лишнего.
- Применяй арт-дирекшн из фазы 2 (палитра, форма, типографика, характер) —
  прототип НЕ должен по умолчанию быть сине-белым, если выбран другой стиль.
  Заготовка ниже нейтральна намеренно; перекрась её под выбранное направление.
- Продумай пустые состояния экранов (из карты), а не только заполненные.
- НЕ использовать localStorage/sessionStorage — только переменные в памяти.
- **Оформляй как полный автономный HTML-документ** с `<!DOCTYPE html>`,
  `<html lang="ru">`, `<head>` и `<meta charset="UTF-8">`, и сохраняй в UTF-8.
  Без этого кириллица и эмодзи ломаются в кракозябру при открытии файла в
  браузере. Используй «рыбу» ниже как внешнюю обёртку.

## Минимальная заготовка

```html
<div class="phone">
  <!-- Экран 1 -->
  <section class="screen active" id="home">
    <h1>Home</h1>
    <button data-goto="detail">Открыть деталь → detail</button>
  </section>

  <!-- Экран 2 -->
  <section class="screen" id="detail">
    <h1>Detail</h1>
    <button data-goto="home">Назад → home</button>
  </section>
</div>

<script>
  const screens = document.querySelectorAll('.screen');
  function show(id){
    screens.forEach(s => s.classList.toggle('active', s.id === id));
  }
  document.querySelectorAll('[data-goto]').forEach(btn => {
    btn.addEventListener('click', () => show(btn.dataset.goto));
  });
</script>

<style>
  .phone{ width:393px; margin:0 auto; border:12px solid #111; border-radius:44px; overflow:hidden; height:852px; position:relative; background:#fff; }
  .screen{ display:none; padding:60px 20px 40px; height:100%; box-sizing:border-box; }
  .screen.active{ display:block; }
  button{ min-height:44px; }
</style>
```

Расширяй заготовку под реальные экраны: добавляй tab bar, modal-переходы
(показ/скрытие поверх), состояния экранов.

## Рыба автономного документа (обязательная обёртка)

Вставляй прототип внутрь этой оболочки — она гарантирует правильную кодировку
при открытии файла напрямую в браузере:

```html
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Название приложения — прототип</title>
</head>
<body>
  <!-- сюда весь прототип: .phone, <script>, <style> -->
</body>
</html>
```

Сохраняй файл в кодировке UTF-8 в выходную папку и показывай пользователю.
