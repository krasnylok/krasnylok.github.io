# lokraftNoto

шрифт с мягкими, умеренными скруглениями для всякого.. создавал на глаз, для красоты

## начертания
* `LokraftNoto-Regular.ttf` — основное прямое начертание (400)
* `LokraftNoto-Italic.ttf` — курсивное начертание (400 italic)

---

## подключение CSS

напрямую
```css
@font-face {
  font-family: 'lokraftNoto';
  src: url('https://krasnylok.github.io/fonts/LokraftNoto-Regular.ttf') format('truetype');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'lokraftNoto';
  src: url('https://krasnylok.github.io/fonts/LokraftNoto-Italic.ttf') format('truetype');
  font-weight: 400;
  font-style: italic;
  font-display: swap;
}

body {
  font-family: 'LokraftNoto', sans-serif;
}
```

---

## локальная установка
1. установи файлы [`LokraftNoto-Regular.ttf`](https://krasnylok.github.io/fonts/LokraftNoto-Regular.ttf) и [`LokraftNoto-Italic.ttf`](https://krasnylok.github.io/fonts/LokraftNoto-Italic.ttf).
2. установка в систему:
   * **linux:** скопируй в `~/.local/share/fonts/` и выполни `fc-cache -fv`.
   * **windows / macOS:** нажми пкм и выбери «Установить».

---

## лицензия
OFL 1.1
