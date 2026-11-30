# Як повторити кейс «WordPress + Elementor: виправлення мобільної версії» на своєму сайті

Це навчальний (practice) сайт вигаданого барбершопу Blade. Це не робота для клієнта, і в портфоліо його треба так і підписувати.
Усе нижче робиться в безкоштовному Elementor, без Elementor Pro. Орієнтовний час: близько години.

Назви кнопок і полів подані англійською, як в англомовному інтерфейсі Elementor. Якщо у вас інтерфейс українською, найпростіше
на час роботи перемкнути мову: Users → Profile → Language → English (United States).

Чесне застереження: шляхи до полів узяті з коду Elementor 4.4.2, я не проклацував їх у редакторі вручну. Якщо якесь поле
стоїть трохи в іншому місці, шукайте його за назвою в тій самій вкладці.

## 1. Підготуйте WordPress
1. Зайдіть в адмінку свого тестового WordPress (wp-admin).
2. Відкрийте Appearance → Themes → Add New Theme, знайдіть тему «Hello Elementor», натисніть Install, потім Activate.
3. Відкрийте Plugins → Add New Plugin, знайдіть плагін «Elementor Website Builder», натисніть Install Now, потім Activate. Якщо відкриється майстер налаштування Elementor, пропустіть його (Skip).
4. Кейс зроблено на WordPress 7.1.5, Elementor 4.4.2, Hello Elementor 3.5.2. З новішими версіями теж має працювати.

## 2. Імпортуйте шаблон сторінки
1. Відкрийте в адмінці Templates → Saved Templates.
2. Натисніть угорі кнопку Import Templates, оберіть файл `elementor-page-before.json` з цієї папки і натисніть Import Now.
3. У списку з’явиться шаблон «Blade Barbershop (practice, BEFORE mobile fix)». Якщо Elementor запитає про дозвіл на завантаження JSON-файлів, погодьтеся (Enable / Continue).

## 3. Створіть сторінку з цього шаблону
1. Відкрийте Pages → Add New Page, назвіть сторінку «Blade» і натисніть кнопку Edit with Elementor.
2. У редакторі відкрийте налаштування сторінки (іконка шестерні або Page Settings у верхній панелі) і в полі Page Layout оберіть «Elementor Canvas». Так зникне шапка і підвал теми, залишиться тільки наша сторінка.
3. На порожньому полі сторінки натисніть сіру іконку папки (Add Template), перейдіть на вкладку My Templates і натисніть Insert біля шаблону Blade. Якщо з’явиться запитання про імпорт налаштувань документа, оберіть будь-який варіант, на результат це не впливає.
4. Відкрийте Навігатор (Structure): клавіші Ctrl+I або іконка шарів у верхній панелі. У ньому видно всі елементи з назвами: Header, Hero, Services, About, Club CTA, Footer і вкладені в них елементи. Далі ми шукатимемо елементи саме за цими назвами.

## 4. Додайте дві картинки
У файлі шаблону картинки порожні, тому їх треба обрати вручну.
1. У Навігаторі розгорніть Hero → Hero image column і клацніть «Hero image». У лівій панелі, вкладка Content, клацніть на поле Image, завантажте файл `images/blade-hero.jpg` і натисніть Select. У полі Image Resolution залиште Full.
2. Так само розгорніть About → About image column, клацніть «About image» і оберіть файл `images/blade-about.jpg`.
3. Натисніть Publish.

## 5. Подивіться на проблеми і зробіть знімки «до»
1. Спочатку відкрийте сторінку на комп’ютері: вона має виглядати акуратно.
2. У редакторі ввімкніть Responsive Mode (іконка з екранами у верхній панелі або Ctrl+Shift+M) і оберіть Mobile (іконка телефона). Тепер сторінку видно так, як на телефоні.
3. Ви маєте побачити сім проблем: меню налізло на логотип, а кнопка «Book now» сплющена; заголовок на весь екран і великі порожні відступи; сторінку можна прокрутити вбік; чотири картки послуг стиснуті в один ряд; у блоці About картинка обрізана у вузьку смужку, а текст заїхав за лівий край; у блоці Club величезні порожні відступи; підвал стиснутий у три вузькі колонки.
4. Знімки «до» найзручніше робити в Chrome на опублікованій сторінці: натисніть F12, потім Ctrl+Shift+M, угорі задайте розмір 390 × 844. Далі натисніть Ctrl+Shift+P, наберіть «screenshot» і оберіть Capture full size screenshot. Зробіть також знімок на ширині 1440: він знадобиться, щоб довести, що комп’ютерна версія не змінилась.

## 6. Виправте кожен елемент у режимі Mobile
Головне правило: перед зміною будь-якого поля переконайтеся, що в редакторі ввімкнено Mobile і що біля назви поля стоїть маленька іконка телефона. Тоді нове значення діє тільки на телефонах, а комп’ютерна версія не змінюється. Якщо біля поля немає іконки пристрою, не чіпайте його: воно змінить усі версії одразу.

Як читати шлях: «Style → Typography → Size» означає вкладку Style у лівій панелі, далі іконку олівця біля слова Typography, далі поле Size. Для контейнерів вкладки називаються Layout, Style, Advanced. Для віджетів: Content, Style, Advanced.
У полях Padding і Margin чотири числа йдуть у порядку: верх / право / низ / ліво. Якщо числа різні, спочатку вимкніть іконку ланцюжка біля поля. Значення 0 px у полі Min Height просто впишіть цифрою 0.

**Секція «Header»**

- **6.1. Елемент «Header»** (контейнер):
   - Layout → Items → Wrap: **Wrap** (на комп’ютері було і залишається: No Wrap).
   - Advanced → Layout → Padding: **16 / 20 / 16 / 20 px** (на комп’ютері було і залишається: 22 / 64 / 22 / 64 px).
   - Layout → Items → Gaps: **14 px** (на комп’ютері було і залишається: 20 px (default)).
- **6.2. Елемент «Logo»** (віджет Heading):
   - Style → Typography → Size: **26 px** (на комп’ютері було і залишається: 30 px).
- **6.3. Елемент «Menu»** (віджет Icon List):
   - Advanced → Layout → Width: **Full Width (100%)** (на комп’ютері було і залишається: Default).
   - Advanced → Layout → Order: **End** (на комп’ютері було і залишається: Default).
   - Style → List → Alignment: **Center** (на комп’ютері було і залишається: Default).
   - Style → List → Space Between: **22 px** (на комп’ютері було і залишається: 40 px).
   - Style → Text → Typography → Size: **13 px** (на комп’ютері було і залишається: 15 px).
   - Style → Text → Typography → Letter Spacing: **1.5 px** (на комп’ютері було і залишається: 2 px).
- **6.4. Елемент «Header button»** (віджет Button):
   - Style → Button → Padding: **12 / 20 / 12 / 20 px** (на комп’ютері було і залишається: 14 / 28 / 14 / 28 px).
   - Style → Typography → Size: **14 px** (на комп’ютері було і залишається: 16 px).

**Секція «Hero»**

- **6.5. Елемент «Hero»** (контейнер):
   - Layout → Container → Min Height: **0 px** (на комп’ютері було і залишається: 780 px).
   - Advanced → Layout → Padding: **40 / 20 / 56 / 20 px** (на комп’ютері було і залишається: 110 / 64 / 110 / 64 px).
   - Layout → Items → Gaps: **36 px** (на комп’ютері було і залишається: 64 px).
- **6.6. Елемент «Hero text column»** (контейнер):
   - Layout → Items → Gaps: **20 px** (на комп’ютері було і залишається: 28 px).
- **6.7. Елемент «Hero eyebrow»** (віджет Heading):
   - Style → Typography → Size: **12 px** (на комп’ютері було і залишається: 14 px).
   - Style → Typography → Letter Spacing: **2.5 px** (на комп’ютері було і залишається: 4 px).
- **6.8. Елемент «Hero heading»** (віджет Heading):
   - Style → Typography → Size: **56 px** (на комп’ютері було і залишається: 112 px).
- **6.9. Елемент «Hero text»** (віджет Text Editor):
   - Style → Typography → Size: **17 px** (на комп’ютері було і залишається: 19 px).
   - Advanced → Layout → Width: **Full Width (100%)** (на комп’ютері було і залишається: Custom, 560 px).
- **6.10. Елемент «Hero stats row»** (контейнер):
   - Layout → Items → Wrap: **No Wrap** (на комп’ютері було і залишається: default (Wrap on mobile)).
   - Layout → Items → Gaps: **16 px** (на комп’ютері було і залишається: 32 px).
   - Advanced → Layout → Margin: **8 / 0 / 0 / 0 px** (на комп’ютері було і залишається: 20 / 0 / 0 / 0 px).
   - Advanced → Layout → Padding: **20 / 0 / 0 / 0 px** (на комп’ютері було і залишається: 28 / 0 / 0 / 0 px).
- **6.11. Елемент «Stat 1»** (контейнер):
   - Layout → Container → Width: **24 %** (на комп’ютері було і залишається: 100% on mobile (Elementor ignores the desktop 33.33 % on phones)).
- **6.12. Елемент «Stat 1 number»** (віджет Heading):
   - Style → Typography → Size: **30 px** (на комп’ютері було і залишається: 40 px).
- **6.13. Елемент «Stat 1 label»** (віджет Text Editor):
   - Style → Typography → Size: **13 px** (на комп’ютері було і залишається: 14 px).
- **6.14. Елемент «Stat 2»** (контейнер):
   - Layout → Container → Width: **32 %** (на комп’ютері було і залишається: 100% on mobile (Elementor ignores the desktop 33.33 % on phones)).
- **6.15. Елемент «Stat 2 number»** (віджет Heading):
   - Style → Typography → Size: **30 px** (на комп’ютері було і залишається: 40 px).
- **6.16. Елемент «Stat 2 label»** (віджет Text Editor):
   - Style → Typography → Size: **13 px** (на комп’ютері було і залишається: 14 px).
- **6.17. Елемент «Stat 3»** (контейнер):
   - Layout → Container → Width: **44 %** (на комп’ютері було і залишається: 100% on mobile (Elementor ignores the desktop 33.33 % on phones)).
- **6.18. Елемент «Stat 3 number»** (віджет Heading):
   - Style → Typography → Size: **30 px** (на комп’ютері було і залишається: 40 px).
- **6.19. Елемент «Stat 3 label»** (віджет Text Editor):
   - Style → Typography → Size: **13 px** (на комп’ютері було і залишається: 14 px).
- **6.20. Елемент «Hero image»** (віджет Image):
   - Style → Image → Height: **430 px** (на комп’ютері було і залишається: 620 px).

**Секція «Services»**

- **6.21. Елемент «Services»** (контейнер):
   - Advanced → Layout → Padding: **56 / 20 / 56 / 20 px** (на комп’ютері було і залишається: 120 / 24 / 120 / 24 px).
   - Layout → Items → Gaps: **16 px** (на комп’ютері було і залишається: 24 px).
- **6.22. Елемент «Services heading»** (віджет Heading):
   - Style → Typography → Size: **40 px** (на комп’ютері було і залишається: 68 px).
- **6.23. Елемент «Services text»** (віджет Text Editor):
   - Style → Typography → Size: **16 px** (на комп’ютері було і залишається: 18 px).
   - Advanced → Layout → Width: **Full Width (100%)** (на комп’ютері було і залишається: Custom, 620 px).
- **6.24. Елемент «Service cards row»** (контейнер):
   - Layout → Items → Direction: **Column (vertical)** (на комп’ютері було і залишається: Row (horizontal)).
   - Layout → Items → Gaps: **12 px** (на комп’ютері було і залишається: 24 px).
   - Advanced → Layout → Margin: **12 / 0 / 0 / 0 px** (на комп’ютері було і залишається: 32 / 0 / 0 / 0 px).
- **6.25. Елемент «Service card 1»** (контейнер):
   - Advanced → Layout → Padding: **22 px** (на комп’ютері було і залишається: 36 / 32 / 36 / 32 px).
- **6.26. Елемент «Card 1 title»** (віджет Heading):
   - Style → Typography → Size: **22 px** (на комп’ютері було і залишається: 26 px).
- **6.27. Елемент «Card 1 price»** (віджет Heading):
   - Style → Typography → Size: **32 px** (на комп’ютері було і залишається: 44 px).
- **6.28. Елемент «Service card 2»** (контейнер):
   - Advanced → Layout → Padding: **22 px** (на комп’ютері було і залишається: 36 / 32 / 36 / 32 px).
- **6.29. Елемент «Card 2 title»** (віджет Heading):
   - Style → Typography → Size: **22 px** (на комп’ютері було і залишається: 26 px).
- **6.30. Елемент «Card 2 price»** (віджет Heading):
   - Style → Typography → Size: **32 px** (на комп’ютері було і залишається: 44 px).
- **6.31. Елемент «Service card 3»** (контейнер):
   - Advanced → Layout → Padding: **22 px** (на комп’ютері було і залишається: 36 / 32 / 36 / 32 px).
- **6.32. Елемент «Card 3 title»** (віджет Heading):
   - Style → Typography → Size: **22 px** (на комп’ютері було і залишається: 26 px).
- **6.33. Елемент «Card 3 price»** (віджет Heading):
   - Style → Typography → Size: **32 px** (на комп’ютері було і залишається: 44 px).
- **6.34. Елемент «Service card 4»** (контейнер):
   - Advanced → Layout → Padding: **22 px** (на комп’ютері було і залишається: 36 / 32 / 36 / 32 px).
- **6.35. Елемент «Card 4 title»** (віджет Heading):
   - Style → Typography → Size: **22 px** (на комп’ютері було і залишається: 26 px).
- **6.36. Елемент «Card 4 price»** (віджет Heading):
   - Style → Typography → Size: **32 px** (на комп’ютері було і залишається: 44 px).

**Секція «About»**

- **6.37. Елемент «About»** (контейнер):
   - Advanced → Layout → Padding: **56 / 20 / 56 / 20 px** (на комп’ютері було і залишається: 120 / 64 / 120 / 64 px).
   - Layout → Items → Gaps: **0 px** (на комп’ютері було і залишається: 0 px).
- **6.38. Елемент «About image»** (віджет Image):
   - Style → Image → Height: **250 px** (на комп’ютері було і залишається: 600 px).
- **6.39. Елемент «About text card»** (контейнер):
   - Advanced → Layout → Margin: **0 px** (на комп’ютері було і залишається: 0 / 0 / 0 / -120 px).
   - Advanced → Layout → Padding: **28 / 24 / 32 / 24 px** (на комп’ютері було і залишається: 64 px).
   - Layout → Items → Gaps: **16 px** (на комп’ютері було і залишається: 22 px).
- **6.40. Елемент «About heading»** (віджет Heading):
   - Style → Typography → Size: **34 px** (на комп’ютері було і залишається: 56 px).
- **6.41. Елемент «About text»** (віджет Text Editor):
   - Style → Typography → Size: **16 px** (на комп’ютері було і залишається: 17 px).

**Секція «Club CTA»**

- **6.42. Елемент «Club CTA»** (контейнер):
   - Layout → Container → Min Height: **0 px** (на комп’ютері було і залишається: 640 px).
   - Advanced → Layout → Padding: **64 / 20 / 64 / 20 px** (на комп’ютері було і залишається: 160 / 64 / 160 / 64 px).
   - Layout → Items → Gaps: **20 px** (на комп’ютері було і залишається: 28 px).
- **6.43. Елемент «CTA heading»** (віджет Heading):
   - Style → Typography → Size: **44 px** (на комп’ютері було і залишається: 88 px).
- **6.44. Елемент «CTA text»** (віджет Text Editor):
   - Style → Typography → Size: **17 px** (на комп’ютері було і залишається: 19 px).
   - Advanced → Layout → Width: **Full Width (100%)** (на комп’ютері було і залишається: Custom, 640 px).
- **6.45. Елемент «CTA button»** (віджет Button):
   - Style → Button → Padding: **18 / 40 / 18 / 40 px** (на комп’ютері було і залишається: 22 / 90 / 22 / 90 px).

**Секція «Footer»**

- **6.46. Елемент «Footer»** (контейнер):
   - Layout → Items → Direction: **Column (vertical)** (на комп’ютері було і залишається: Row (horizontal)).
   - Layout → Items → Gaps: **18 px** (на комп’ютері було і залишається: 40 px).
   - Advanced → Layout → Padding: **36 / 20 / 36 / 20 px** (на комп’ютері було і залишається: 48 / 64 / 48 / 64 px).
- **6.47. Елемент «Footer logo»** (віджет Heading):
   - Advanced → Layout → Width: **Full Width (100%)** (на комп’ютері було і залишається: Custom, 30 %).
   - Style → Alignment: **Center** (на комп’ютері було і залишається: Default (left)).
- **6.48. Елемент «Footer hours»** (віджет Text Editor):
   - Advanced → Layout → Width: **Full Width (100%)** (на комп’ютері було і залишається: Custom, 40 %).
- **6.49. Елемент «Footer note»** (віджет Text Editor):
   - Advanced → Layout → Width: **Full Width (100%)** (на комп’ютері було і залишається: Custom, 30 %).
   - Style → Alignment: **Center** (на комп’ютері було і залишається: Right).

Після останнього елемента натисніть Publish.

## 7. Додайте CSS
Три дрібниці безкоштовний Elementor не вміє, тому вони зроблені через CSS.
1. Відкрийте в адмінці Appearance → Customize → Additional CSS.
2. Вставте туди весь вміст файлу `fix.css` і натисніть Publish.
3. Увесь цей CSS лежить усередині `@media (max-width: 767px)`, тому діє тільки на телефонах.

## 8. Перевірте результат і зробіть знімки «після»
1. Відкрийте сторінку в Chrome на ширині 390, як у кроці 5. Меню має стояти окремим рядком під логотипом, заголовок вміщатися у два рядки, картки послуг іти одна під одною, сторінка не повинна прокручуватися вбік.
2. Зробіть повний знімок на ширині 390 і ще один на ширині 1440.
3. Порівняйте два знімки 1440 «до» і «після»: вони мають бути однакові. У моїй перевірці різниця була 0 пікселів.
4. Для портфоліо складіть картинки «Before | After» з двох знімків одного блоку поруч, розмір 1000 × 750. Готові приклади: `before-after-1.png`, `before-after-2.png`, `before-after-3.png`.
5. На Upwork використайте тексти з файлу `portfolio-item.md`. У них уже написано, що це навчальний сайт, а не платний клієнт.
