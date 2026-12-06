# Промпты для фона первого экрана

## Почему без символов

Сетка на полу читается как узор паркета, компас на полке — как будильник
или барометр. Человек, который не сталкивался с Васту, не считывает эти
предметы как знак; он просто видит непонятную деталь и начинает разглядывать
её вместо заголовка.

Васту продаётся не предметами, а состоянием: **порядок, симметрия, мягкий
утренний свет, натуральные материалы, пустота**. Это считывается без
объяснений. Поэтому в промпте остаются интерьер и свет, а символы убраны.

---

## A. Основной — гостиная, утро

**EN:**

> Editorial architectural photograph of a serene minimalist living room for a
> premium interior studio. Warm ivory and sand palette: hand-troweled
> lime-plaster wall with subtle texture, pale oak plank floor, floor-to-ceiling
> sheer linen curtains diffusing soft early-morning light from the right. On the
> right, a low travertine console with a tall ceramic vase of dried pampas
> grass, a stack of art books and a small stone bowl. A linen armchair, a
> paper-shade floor lamp, a wool throw. Everything aligned and calm, generous
> negative space, nothing out of place. Quiet luxury, Japandi, wabi-sabi.
> Medium format photography, 35 mm lens, f/4, natural light, soft contrast,
> fine grain. Composition: the left 55% is a calm empty plaster wall for a large
> headline; furniture and light on the right third; no small objects in the
> lower-left. 16:9.

**Параметры Midjourney:** `--ar 16:9 --style raw --v 7`

**RU:**

> Редакционная интерьерная фотография спокойной минималистичной гостиной для
> премиальной интерьерной студии. Тёплая палитра: крем и песок, стена из
> известковой штукатурки с мягкой фактурой, пол из светлого дуба, льняные
> шторы от пола до потолка рассеивают мягкий утренний свет справа. Справа
> низкая консоль из травертина, на ней высокая керамическая ваза с сухим
> папоротником, стопка книг по искусству и небольшая каменная чаша. Льняное
> кресло, торшер с бумажным абажуром, шерстяной плед. Всё выровнено, ничего
> лишнего, много воздуха. Тихая роскошь, японди, ваби-саби. Съёмка на средний
> формат, 35 мм, f/4, естественный свет, мягкий контраст, мелкое зерно.
> Композиция: левые 55% — спокойная пустая стена под крупный заголовок,
> мебель и свет — в правой трети. 16:9.

---

## B. Альтернатива — спальня, симметрия

Симметрия двух тумбочек и ламп читается как баланс — без единого символа.

**EN:**

> Editorial photograph of a calm minimalist bedroom in warm ivory and sand
> tones: low linen-upholstered bed, two matching pale-oak bedside tables with
> ceramic table lamps, sheer linen curtains, soft morning light from the right.
> Lime-plaster wall, oak floor, a wool throw, nothing on the walls. Perfect
> symmetry, quiet, expensive, no clutter. Medium format, 35 mm, f/4, natural
> light, soft contrast. Composition: left 55% empty plaster wall for a
> headline, bed and light on the right. 16:9.

---

## C. Деталь для мобильного фона

**EN:**

> Minimal still life detail: warm ivory lime-plaster wall, the soft shadow of a
> linen curtain, a travertine surface with a single ceramic vase and dried
> grasses at the right edge. Almost abstract, only light and texture, no
> objects in focus. Fine art photography, 50 mm, f/2.8, natural light, low
> contrast, warm white balance. Vertical 4:5, empty upper half for a headline.

---

## Негативный промпт

> no compass, no clock, no grid, no geometric inlay, no mandala, no yantra,
> no religious symbols, no statues, no altar, no crystals, no incense, no
> candles, no esoteric props, no people, no hands, no text, no letters, no
> logos, no watermarks, no clutter, no bright colors, no neon, no HDR, no
> fisheye, no harsh contrast, no busy patterns, no dark objects on the left

---

## Технические требования

- **Размер:** 2560×1440 или 2400×1350, 16:9; отдельный вертикальный кроп
  1080×1350 для мобильного.
- **Левая половина** — без деталей и резких линий: там заголовок в три строки.
  Пустая стена должна занимать не меньше 55% кадра.
- **Правые 40%** — свет, консоль, ваза. Ничего мелкого и тёмного в правом
  нижнем углу: на фоне крупного текста такие предметы читаются как мусор.
- **Контраст:** после кремового градиента текст `#3B2A1E` должен давать
  не ниже 7:1. Проверять на реальной картинке, а не на глаз.
- **Цвет:** только тёплый крем, песок, латунь, олива. Белый `#FFFFFF` не
  использовать.
- **Вес:** JPG/WebP до 350 КБ.

## Как заменить

Файл уже подключён: `assets/img/hero-bg.webp`. Достаточно положить новое
изображение с тем же именем — код менять не нужно. Если фон нужно временно
убрать, в `assets/js/config.js` поставить `heroBackground: ""` — вернётся
оформленная пластина из прайса.

На мобильном фон приглушается сильнее (вертикальный кремовый градиент),
потому что текст занимает всю ширину. Если для мобильного будет отдельный
вертикальный кадр — положить его как `hero-bg-mobile.webp` и добавить
в CSS правило `background-image` для `max-width: 980px`.
