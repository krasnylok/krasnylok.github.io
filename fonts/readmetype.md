# lokraftType

шрифт с засечками для кода и всякогою. создавал для хорошей читаемости символов и комфортной работы с текстом.

## начертания
* `LokraftType-Regular.ttf` — основное прямое начертание (400)
* `LokraftType-Italic.ttf` — курсивное начертание (400 italic)

---

## подключение CSS

напрямую
```css
@font-face {
  font-family: 'lokraftType';
  src: url('http://krasnylok.github.io/fonts/LokraftType-Regular.ttf') format('truetype');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'lokraftType';
  src: url('http://krasnylok.github.io/fonts/LokraftType-Italic.ttf') format('truetype');
  font-weight: 400;
  font-style: italic;
  font-display: swap;
}

code, pre {
  font-family: 'lokraftType', monospace;
}
```

---

## локальная установка
1. скачай файлы [`LokraftType-Regular.ttf`](http://krasnylok.github.io/fonts/LokraftType-Regular.ttf) и [`LokraftType-Italic.ttf`](http://krasnylok.github.io/fonts/LokraftType-Italic.ttf).
2. установка в систему:
   * **linux:** скопируй в `~/.local/share/fonts/` и выполни `fc-cache -fv`.
   * **windows / macOS:** нажми пкм и выбери «Установить».
3. выбери **`lokraftType`** в настройках своего терминала или редактора кода (VS Code, Kate и др.).

---

## лицензия
OFL 1.1
