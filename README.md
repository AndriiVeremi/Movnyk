<p align="center"><img src="desktop/mark.png" width="72" alt=""></p>
<h1 align="center">Movnyk</h1>
<p align="center"><strong>Переклад чату WoW Forever українською та іншими мовами</strong><br>Chat translation and multilingual replies for WoW Forever</p>

<p align="center"><a href="https://github.com/AndriiVeremi/Movnyk/releases/download/v2.0.0-beta.36/Movnyk-Setup.exe"><strong>Інсталятор Windows x64</strong></a> &nbsp; · &nbsp; <a href="https://github.com/AndriiVeremi/Movnyk/releases/download/v2.0.0-beta.36/Movnyk-portable.zip"><strong>Портативний ZIP</strong></a> &nbsp; · &nbsp; <a href="GUIDE.uk.md">Інструкція</a> &nbsp; · &nbsp; <a href="#english">English</a></p>

![Переклад повідомлень групи, гільдії та приватного чату над оригіналами](docs/images/chat.jpg)

## Як почати

Для звичайної гри встановіть [програму з Microsoft Store](https://apps.microsoft.com/detail/9NGX5C7RCMP1) та [аддон із CurseForge](https://www.curseforge.com/wow/addons/movnyk). Кожен магазин оновлює свою частину. Після оновлення аддона перезапустіть WoW. Версії в магазинах і на GitHub можуть відрізнятися.

Для тестування виберіть один із двох файлів нижче. Перед запуском закрийте іншу копію Movnyk. Архіви **Source code** на GitHub містять лише документацію, ілюстрації та ліцензії. Якщо у вас уже є аддон beta.33, достатньо оновити програму Windows. [Що змінилося у тестовій збірці](https://github.com/AndriiVeremi/Movnyk/releases/tag/v2.0.0-beta.36).

**Уже користуєтеся тестовою версією?** Якщо в налаштуваннях ще немає пункту **Також перевіряти тестові версії**, завантажте новий інсталятор вручну й запустіть його поверх попередньої версії. Для портативної копії [оновіть ZIP](GUIDE.uk.md#портативна-версія) та збережіть папку **Data**. Щоб дізнаватися про наступні тестові випуски, увімкніть цей пункт у розділі **Гра й оновлення** й збережіть зміни.

**[Movnyk-Setup.exe](https://github.com/AndriiVeremi/Movnyk/releases/download/v2.0.0-beta.36/Movnyk-Setup.exe)** містить програму й аддон для спільного тестування. Для оновлення наявної програми завантажте тільки інсталятор. Якщо аддон уже є з CurseForge, залиште його на місці. Переконайтеся, що інсталятор показує шлях до вашої папки `_forever_`. Він збереже копію попереднього аддона й оновить його разом із програмою. Після оновлення залишається одна остання перевірена резервна копія програми. [Як працює очищення](GUIDE.uk.md#оновлення-й-повернення-до-попередньої-версії). [Раніше опубліковані версії](https://github.com/AndriiVeremi/Movnyk/releases) можуть мати інший порядок запуску.

1. Закрийте WoW. Видаляти стару програму не потрібно. Якщо Movnyk завис, інсталятор запропонує завершити його. Спочатку збережіть чернетку. Перевірте [контрольну суму](https://github.com/AndriiVeremi/Movnyk/releases/download/v2.0.0-beta.36/SHA256SUMS.txt) завантаженого файлу. Інсталятор без цифрового підпису. Не вимикайте захист Windows.
2. Виберіть **Українська** або **English**. Під час оновлення виберіть **Залишити як є**, щоб зберегти поточні мови. Перевірте папку `_forever_` або вкажіть її через **Огляд…**. Натисніть **Встановити** або **Оновити**. Запустіть гру у віконному режимі або у вікні на весь екран.
3. Movnyk запуститься в треї біля годинника. Під час першого входу в гру прочитайте запит і дозвольте передачу чату, якщо згодні. Перший запуск мовних моделей потребує інтернету.

**[Портативна версія](https://github.com/AndriiVeremi/Movnyk/releases/download/v2.0.0-beta.36/Movnyk-portable.zip)** працює без встановлення програми. Закрийте іншу копію Movnyk, розпакуйте весь ZIP у власну папку та запустіть **Movnyk.exe**. Якщо аддон відсутній або застарілий, скористайтеся пунктом **Налаштування → Гра й оновлення → Встановити аддон**. Профіль і моделі зберігаються окремо в **Data**. [Як додати аддон та оновлювати ZIP](GUIDE.uk.md#портативна-версія).

**Немає вкладки «Чат» біля мінікарти?** Перевірте версію аддона в **Налаштування → Гра й оновлення → Підключення** під час гри. Якщо аддон старіший, натисніть **Оновити аддон**, підтвердьте заміну й перезапустіть WoW. [Як залишити тільки переклад](GUIDE.uk.md#як-залишити-тільки-переклад).

Щоб **оновлювати аддон після виходу з гри**, відкрийте **Налаштування → Гра й оновлення → Оновлення**, увімкніть **Оновлювати аддон після закриття WoW** і збережіть зміни. Залиште Movnyk у треї. Після завершення WoW програма збереже резервну копію старішого аддона й встановить версію зі свого комплекту. Початково ввімкнено ручне оновлення.

### Чат видно, але він порожній

У WoW введіть `/movnyk test de` (для перекладу на німецьку — `/movnyk test en`) й залишайте гру активною 5–10 секунд. Інші гравці тестової фрази не бачать.

- **Тест з’явився.** Перевірте **Movnyk → Канали** біля мінікарти. Попросіть іншого гравця написати у вибраному каналі. Власні репліки аддон пропускає.
- **Тесту немає.** Натисніть правою кнопкою значок Movnyk біля годинника → **Перевірити підключення**. Якщо бачите **Немає сигналу**, у грі відкрийте **Додатково**, перенесіть смужку у вільний кут, виберіть клітинку **3 px** й повторіть тест.

[Що означають стани підключення](GUIDE.uk.md#якщо-чат-видно-але-він-порожній)

### Офлайн-переклад

**Три режими офлайн-перекладу** доступні в програмі Windows у **Налаштування → Переклад**.

| Режим | Як працює |
| --- | --- |
| **Швидкий** | Bergamot. Увімкнено за замовчуванням. |
| **Якісний** | Hy-MT3 перекладає напряму між підтримуваними мовами. |
| **Розумний** | Bergamot перекладає з англійської та на англійську. Решту пар обробляє Hy-MT3. |

Для **Якісного** або **Розумного** режиму натисніть **Завантажити пакет** один раз (приблизно 1,35 ГБ). Дочекайтеся напису **Файли перевірено**, натисніть **Перевірити переклад** і **Зберегти**. Якщо пакет недоступний або черга перевантажена, працює швидкий переклад.

**Безкоштовний офлайн-переклад** увімкнено за замовчуванням. У **Налаштування → Переклад → Мови для гри без інтернету** виберіть потрібні мови та напрямки або підготуйте базовий комплект української, англійської й російської. Ключ API для цього не потрібен. [Докладніше про офлайн-переклад і уточнення через OpenAI](GUIDE.uk.md#безкоштовний-офлайн-переклад).

Переклад з’являється автоматично на прозорому тлі над чатом WoW. Початковий час показу становить 20 секунд. Щоб залишити рядки на екрані, натисніть правою кнопкою значок Movnyk біля годинника й виберіть **Налаштування → Вигляд чату → Прозорий чат → Показувати постійно → Зберегти**. Після бою Movnyk намагається відновити доступні через API гри рядки та позначає їх «Після бою».

## Історія й мова

Підказки є в **Довідці → Історія й мова** біля мінікарти.

- **Мова гравця.** У вікні відповіді клацніть репліку правою кнопкою → **Мова гравця**. Movnyk повторно перекладе цей рядок і збереже вибір для наступних повідомлень і відповідей. Виберіть **Автоматично**, щоб скасувати прив’язку. Для разової повторної спроби є **Перекласти ще раз**.
- **Пріоритет.** У черзі аддона першими йдуть приватні повідомлення та попередження рейду, далі група, рейд і підземелля. Черга також залишає час для звичайних каналів.
- **Оригінал.** Виберіть **Чат → Оригінальний текст у Movnyk → При наведенні** й затримайте вказівник над перекладом. Якщо оригінал уже показано під рядком або обидва тексти однакові, додаткова підказка не з’явиться.
- **Історія.** Тримайте **Alt** і прокручуйте коліщатко над прозорим чатом. Згасання призупиниться. Кнопка **↓ До останніх** покаже кількість нових рядків і поверне вниз. Відпустіть Alt, щоб повернутися до звичайного режиму. Доступні переклади з останніх 100 записів поточного сеансу. Запис історії на диск для цього не потрібен.
- **Повтори** об’єднуються одразу. Якщо один гравець надсилає те саме повідомлення в той самий канал із паузами менш як 3 секунди, п’ять копій утворюють один рядок із позначкою **×5**. Після паузи від 3 секунд або іншої репліки цього гравця в тому самому каналі починається новий рядок. Це діє в гільдії, загальних каналах з відомим номером та чаті поруч. Приватні, групові, рейдові й відновлені після бою повідомлення залишаються окремими.

Для режиму **Як у програмі** підказки при наведенні та об’єднання повторів можна вимкнути окремо в **Налаштування → Вигляд чату**. Збережену мову можна видалити в **Історія та сповіщення** кнопкою **×** біля імені.

## Довідка й фон чату

Натисніть лівою кнопкою значок Movnyk біля мінікарти → **Довідка** або введіть `/movnyk help`. Вкладка **Відповіді** підкаже, як написати гравцеві. Поруч є **Команди**, **Вигляд і канали** та **Історія й мова**.

Для кращого контрасту натисніть **Фон із програми** внизу вкладки **Чат**. Кожне натискання змінює прозорість усієї панелі чату із заокругленими кутами. Яскравість тексту залишається сталою. Коли останнє повідомлення зникає, фон теж зникає.

| Команда | Що побачите |
| --- | --- |
| `/movnyk bg 75` | Легке затемнення. Замість 75 можна вказати будь-яке ціле число від 0 до 100. |
| `/movnyk bg 0` | Суцільний чорний фон під текстом. |
| `/movnyk bg 100` | Повністю прозорий фон. |
| `/movnyk bg auto` | Значення з програми Windows. Спочатку це 100%. |

У Windows відкрийте **Налаштування → Вигляд чату → Прозорість фону чату**. Перевірте приклад над повзунком і натисніть **Зберегти**. Значення з гри має пріоритет, доки не повернетеся до `/movnyk bg auto`.

## Вигляд і розташування чату

У меню біля мінікарти перевірте **Тест перекладу**. На вкладці **Чат** виберіть **Обидва чати**, **Без дублів** або **Сховати чат WoW**. Вибір діє протягом сеансу. Показ оригіналів у Movnyk налаштовується окремо. **Enter** повертає чат WoW для введення, а **Чат → Обидва чати** скасовує приховування. **Shift + лівий клік** по значку ховає переклад і повертає чат WoW. Правий клік зупиняє передачу.

Якщо значок рухається по колу на квадратній карті, виберіть **Додатково → Форма мінікарти → Квадрат**. У Windows у розділі **Вигляд чату → Кольори тексту чату** виберіть «Класична», «Крижана» або «Пергамент». Власні кольори каналів мають пріоритет. Шрифт, контур та інтервали налаштовуються окремо. У **Історії та сповіщеннях** можна окремо налаштувати звуки приватних повідомлень і згадок та підсвітку згадок.

Натисніть значок Movnyk біля мінікарти → **Чат → Пересунути чат**. Перетягніть рамку в потрібне місце й потягніть за правий нижній кут, щоб змінити розмір. **Готово** зберігає положення у режимі **Вільно**, **Esc** скасовує зміни. Вікно відповіді залишається закритим.

## Короткі повідомлення

У класичній схемі прозорого чату ніки бірюзові. Згадки виділяються золотим у всіх схемах. Movnyk розгортає ігровий сленг перед перекладом. Наприклад, «Кикни каст» означає перервати заклинання, а «Кикни его из пати» — виключити гравця з групи. Знайомі ігрові терміни перекладаються за словником. Для решти тексту між російською й українською Bergamot використовує англійську як проміжну мову. Для уточнення коротких реплік Movnyk враховує до чотирьох повідомлень за останні 90 секунд в одному каналі або приватній розмові.

Movnyk розпізнає короткі репліки за словами й попередніми повідомленнями того самого гравця. Наприклад, **Still here?** перекладається з англійської як **Ще тут?** Завантаження нової мовної моделі не зупиняє переклад доступними моделями. Якщо для окремої репліки потрібна нова модель, переклад цієї репліки може з’явитися пізніше.

## Відповідайте своєю мовою

У прозорому чаті натисніть **стрілку біля перекладу** або **назву каналу**, щоб відповісти туди само. Лівий клік по **ніку** одразу відкриває приватну відповідь. Правий клік відкриває меню гравця. Поле відповіді відкривається внизу чату навіть без автопідстановки. Тоді доступна кнопка **Копіювати**. Для нового повідомлення натисніть **олівець**, виберіть **Відповісти** біля мінікарти або введіть `/movnyk chat`. У полі під повідомленнями перевірте адресата, канал і мову. Пишіть своєю мовою без команди каналу.

**Коли потрібен переклад?** Якщо мова репліки збігається з вибраною мовою чату, Movnyk показує повідомлення без змін і відкриває відповідь у режимі **Оригінал**. Для іншомовної репліки програма пропонує перекласти відповідь мовою гравця. У змішаній групі Movnyk робить цей вибір окремо для кожної репліки.

**Швидка відповідь.** Натисніть правою кнопкою на нік у чаті Movnyk і виберіть п’ятий пункт **Швидка відповідь** одразу після **Ще**. У приватній розмові він четвертий, бо дія «Приватно» там зайва. Виберіть, наприклад, **Привіт!** або **Дякую!**. Фраза додасться до чернетки відповіді в тому самому каналі. Перевірте переклад і адресата перед натисканням Enter.

**Як написати гравцям поруч.** Натисніть олівець **«Нове повідомлення»** внизу праворуч або **Movnyk біля мінікарти → Відповісти**. У першому списку змініть `/p · Група` на **`/s · Поруч`**. Напишіть текст без `/s`. Нові повідомлення в канал за замовчуванням ідуть у режимі **Оригінал**. Для разового перекладу виберіть мову біля каналу. Якщо на кнопці **Відправити в WoW**, натисніть Enter у Movnyk, перевірте текст і натисніть Enter у грі. Прихований чат WoW тимчасово з’явиться для підтвердження. Якщо на кнопці **Копіювати**, скопіюйте текст і в грі натисніть **Enter → Ctrl+V → Enter**. [Приклад для прихованого чату](GUIDE.uk.md#як-написати-гравцям-поруч)

- **Вставляти вручну** — Виберіть цей варіант під час першого входу. У Movnyk натисніть **Копіювати** або **Enter**. У WoW відкрийте порожній рядок клавішею **Enter**, вставте переклад через **Ctrl+V** і перевірте адресата. Для Battle.net виберіть одержувача в самій грі.
- **Заповнювати поле WoW** — Це окремий експериментальний дозвіл під час першого входу або в меню біля мінікарти → **Відповіді**. Поза боєм натисніть **Відправити в WoW** або **Enter** у Movnyk. Перевірте текст у полі гри й натисніть **Enter у WoW** для надсилання. Якщо поле залишилось порожнім, поверніться до чернетки й натисніть значок копіювання.
- **Один Enter** — Увімкніть **Заповнювати поле WoW** і **Надсилати одним Enter у Movnyk · на сеанс**. Дозвіл діє до вимкнення аддона або перезавантаження інтерфейсу. Якщо кнопка має напис **Надіслати**, Enter у Movnyk запускає одну спробу надсилання без другого Enter у грі. Поза боєм це доступно для привату WoW, групи, рейду, підземелля та гільдії за умови, що клієнт дозволяє дію. Для загального й торгового каналів використовуйте чернетку, а для Battle.net — копіювання.

Якщо вибрано переклад, після паузи в наборі він з’явиться над полем. Перевірте його, канал і адресата перед Enter. Після підтвердження від гри рядок **Ви** показує ваш текст мовою, якою ви його набрали. Ручна вставка, зміни після вставлення або відсутність підтвердження можуть залишити розмову без цього рядка. Вхідний переклад завжди з’являється в прозорому чаті. [Як відповісти й перевірити результат](GUIDE.uk.md#як-відповісти-прямо-в-грі)

### Повне вікно у Windows

![Вибір гравця, переклад української відповіді німецькою та перевірка змісту](docs/images/reply.jpg)

Натисніть значок Movnyk біля годинника або **Ctrl+Shift+T**. Тут доступні **Останній**, **Розмова**, **Лише текст**, швидкі фрази й перевірка зворотного перекладу. **Enter** копіює оригінал або переклад відповіді, наприклад `/p Alex, Thanks!` для групи або `/cw Neri Frost Thanks!` для приватної відповіді персонажу з подвійним ім’ям. Позначка **Ви · скопійовано** фіксує копіювання. Вставте відповідь у порожнє поле WoW та перевірте її перед надсиланням.

Movnyk захищає від перекладу імена персонажа та останніх 50 співрозмовників. У **Відповідях** увімкніть пояснення скорочень, щоб бачити підказки до ігрових термінів, зокрема LF2M, AQ40 і BWL.

## Налаштування й дані

Заповнення поля WoW тимчасово записує переклад вашої відповіді й службові дані в локальні файли шрифтів аддона. Після збою дані можуть лишитися на диску. Схвалення цього способу Blizzard не підтверджено. Його можна вимкнути в меню біля мінікарти → **Відповіді → Заповнювати поле WoW**. Ручне копіювання й вхідний переклад залишаться доступними. [Як обробляються дані](PRIVACY.md)

У **Відповідях** біля мінікарти є **Колесо відповідей** та **Змінити фрази**. Колесо додає готову фразу до чернетки WoW без перекладу. У програмі Windows власні швидкі фрази для перекладу налаштовуються окремо через **Налаштування → Відповіді → Швидкі відповіді**.

Для виправлення перекладу натисніть правою кнопкою нік у прозорому чаті й виберіть **Ще → Виправити переклад**. Виберіть одноразове виправлення або запам’ятайте конкретну фразу для цього напрямку. Приватні повідомлення виключені.

![Вибір української мови та локального перекладача в програмі](docs/images/prefs.jpg)

| Команда | Дія |
| --- | --- |
| `/movnyk` | Канали, вигляд перекладу та мова аддона |
| `/movnyk view dock` · `/movnyk view chat` | Показати переклад над чатом або поверх оригіналів |
| `/movnyk off` · `/movnyk on` | Очистити чергу й зупинити передачу або відновити її |
| `/movnyk revoke` | Відкликати згоду на передачу чату й заповнення поля WoW |
| `/movnyk recover off` | Вимкнути відновлення після бою |
| `/movnyk chat` · `/movnyk draft` | Нове повідомлення у прозорому чаті |
| `/movnyk native` | Відкрити вкладку «Відповіді» |
| `/movnyk overlay` | Знову показати прихований прозорий чат |
| `/movnyk wheel` · `/movnyk wheel edit` | Колесо з вісьмома відповідями або редагування фраз |

Після згоди аддон відображає імена, вибрані повідомлення, зокрема приватні, і положення чату в кольоровій смужці. Її може захопити запис екрана. Програма зчитує смужку з активного вікна Forever. Локальний переклад працює на ПК, запис історії вимкнено за замовчуванням. У розділі **Уточнення через OpenAI** можна ввімкнути платні запити за власним ключем API. Автоматичне уточнення для /s та /y вмикається окремо. Історія, приватні повідомлення й відповіді залишаються на ПК. Подробиці у [правилах приватності](PRIVACY.md).

<a id="english"></a>
## English

For regular play, get the [Windows app from Microsoft Store](https://apps.microsoft.com/detail/9NGX5C7RCMP1) and the [WoW addon from CurseForge](https://www.curseforge.com/wow/addons/movnyk). Each updates separately. Restart WoW after updating the addon. Store versions may differ from GitHub test builds.

To try a test build, choose the installer or the portable ZIP. Close other copies of Movnyk first. GitHub’s **Source code** archives contain only documentation, images and licenses.

**Already testing?** If your settings have no option to check for test releases, download and run the installer over your current version. For the portable build, update the ZIP and keep your **Data** folder. Turn on **Include test releases** under **Program** and save your settings to get future test notifications.

**Movnyk translates incoming WoW Forever chat in a transparent overlay.** Click the arrow beside a translation or its channel label to reply there. Left-click a player’s name to whisper or right-click it for reply options. The reply field opens at the bottom of the overlay even when insertion is unavailable. Use **Copy** in that case. To start a new message, use the pencil button, **Reply** in the minimap menu or `/movnyk chat`. Confirm the channel, recipient and language, then type in your own language.

**When does Movnyk translate?** Messages in your chosen reading language appear unchanged. Replies to them start in **Original** mode. For messages in other languages, Movnyk offers to translate your reply into the sender’s language. Each message is handled separately, even in a multilingual party.

**Quick reply.** Right-click a player’s name in Movnyk and choose **Quick reply**, the fifth item just below **More**. In a whisper it comes fourth, since there is no separate Whisper action. Pick **Hello!** or **Thanks!** to add it to your draft in the same channel. Check the translation and recipient before pressing Enter.

**To speak to nearby players**, click the **New message** pencil at the bottom right or choose **Reply** from the minimap menu. Change `/p · Party` to **`/s · Local`** and type without `/s`. New channel messages default to **Original**. To translate just this message, choose a language next to the channel. With **Send to WoW**, press Enter in Movnyk, review the draft, then press Enter in WoW. Hidden WoW chat reappears temporarily. With **Copy**, copy the text and press **Enter → Ctrl+V → Enter** in WoW. Local chat always requires confirmation in the game.

- **Paste manually** on first use lets Movnyk translate the chat and copy your replies. Click **Copy** or press **Enter** in Movnyk. In WoW, press **Enter** to open an empty chat field, paste with **Ctrl+V** and check the recipient. Choose Battle.net recipients in the game.
- **Fill in WoW chat** is experimental and requires explicit consent on first use or under **Replies** in the minimap menu. Outside combat, click **Send to WoW** or press **Enter** in Movnyk. Review the text and press **Enter in WoW** to send it. If the field stays empty, reopen your draft and click the copy icon.
- **One Enter** — Enable **Fill in WoW chat** and **Send with one Enter in Movnyk · this session**. The second permission expires when you disable the addon or reload the UI. With **Send** visible, Enter in Movnyk requests one send without another Enter in the game. This applies to regular WoW whispers, party, raid, instance and guild outside combat when the client allows it. Use a draft for General and Trade, and copy for Battle.net.

When you choose a translation, the overlay previews it locally after a pause in typing. Check it, the channel and the recipient before pressing Enter. After a matching game confirmation, **You** shows the text you typed in your own language. Manual pastes and edits in WoW may have no matching confirmation.

The experimental handoff temporarily writes translated replies and routing data into local addon font files. Data may remain after a crash. Blizzard approval is unconfirmed. Turn it off under **Replies → Fill in WoW chat** to continue with manual paste. The reply wheel inserts preset phrases for review without translation. Optional saved corrections are specific to the exact phrase and language pair.

### Empty chat window

In WoW, enter `/movnyk test de` and keep the game in focus for 5–10 seconds. Use `/movnyk test en` if your target language is German. Only you see the test.

- **The test appears.** Open **Movnyk → Channels** by the minimap. Ask another player to send a new line in a selected channel. The addon skips your own messages.
- **The test is missing.** Right-click the Movnyk tray icon → **Check connection**. If you see **No signal**, go to **Advanced** in the addon, move the strip to a clear corner, set the cell size to **3 px** and repeat the test. **Previously received** after switching to Windows means Movnyk has seen the signal before.

### Translation and chat settings

**Settings → Translation** offers three offline modes. **Fast** is the default. **Quality** translates directly between supported languages. **Smart** uses fast translation for English and direct translation for other supported pairs. For Quality or Smart, select **Download pack** (about 1.35 GB), wait for **Files verified**, then choose **Test translation** and **Save**.

Classic uses cyan player names in the overlay. Mentions stay gold in every palette. Movnyk expands common WoW slang in nine languages before translating. The offline Russian–Ukrainian glossary handles familiar terms directly. Bergamot translates the remaining Russian–Ukrainian text via English. Short follow-ups can use up to four lines from the same channel or private conversation within 90 seconds.

Click the minimap icon and check **Test translation** first. In **Chat**, choose **Both chats**, **Hide duplicates** or **Hide WoW chat** for this session. Set **Original text in Movnyk** separately. **Enter** temporarily restores WoW chat for typing. **Chat → Both chats** cancels hiding. Shift + left click the icon to hide the overlay and restore WoW chat. Right-click to stop sharing.

If a square minimap reports the wrong shape, choose **Advanced → Minimap shape → Square**. In the Windows app, choose Classic, Frost or Parchment under **Chat appearance → Chat text colors**. Custom channel colors take priority. Font, line spacing and outline are independent. You can set whisper audio, mention audio and highlighting independently. In the full Windows window, **Last sender** returns to the recent conversation. Add up to six quick replies in settings. Each phrase goes into an editable draft.

Hold **Alt** and scroll over the overlay to review translations. **↓ Latest** shows the new message count. Release Alt to return to live chat. Hover over a translation to see the original. Right-click a message in the reply window → **Player language** to save a choice or return to **Automatic**. Choose **Translate again** to retry. Whispers and raid warnings have priority. Rapid repeats by the same player in the same public, local or guild channel share one line and a counter such as **×5**. A gap of 3 seconds or a different message by the same player in that channel starts a new line. You can disable hover tips and grouping under **Chat appearance**.

Click the Movnyk minimap icon → **Help** or enter `/movnyk help` for replies, commands and layout. The bottom middle button in addon settings cycles through background options. Use `/movnyk bg 75` for light shading across the entire rounded chat panel, 0 for solid black or 100 for clear. Use `/movnyk bg auto` to follow **Settings → Chat appearance → Chat background transparency** in Windows (default 100%). Adjust the slider, check the preview and save.

**[Portable ZIP](https://github.com/AndriiVeremi/Movnyk/releases/download/v2.0.0-beta.36/Movnyk-portable.zip)** is an alternative to setup. Close any running copy, extract the entire archive to a writable folder and run **Movnyk.exe**. Settings and models live in **Data**. If the addon is missing or outdated, use **Settings → Program → Install addon**. Both downloads include the current addon. Both builds are unsigned.

1. Close WoW, save your draft and quit Movnyk from the tray. Run [Movnyk-Setup.exe](https://github.com/AndriiVeremi/Movnyk/releases/download/v2.0.0-beta.36/Movnyk-Setup.exe). Choose **English**, **Українська** (default), or **Keep current** when updating. Check the detected Forever folder or use **Browse…**. Choose **Install** or **Update** to install both the app and addon. The installer is unsigned.
2. Movnyk starts in the system tray. Start WoW Forever in windowed or borderless mode. Review the sharing prompt. After consent, translations appear automatically over the game. Use **Settings → Translation → Languages for offline play → Prepare offline** to download Ukrainian, English and Russian models in advance (up to 130 MB). The default 20-second timer pauses while you are away from WoW. You can keep translations on screen in chat appearance settings.
3. Click the Movnyk minimap icon and select **Chat → Move chat**. If the Chat tab is missing, check **Settings → Program → Connection** while playing, choose **Update add-on** if offered and restart WoW. Drag the frame to move it or the bottom right corner to resize it. Click **Done** to save the **Custom** layout or press **Esc** to cancel.
4. For the full reply window, click the tray icon or press **Ctrl+Shift+T**. Choose a player, channel or **Text only**. **Enter** copies your original or translated reply. Paste it into an empty chat field in WoW, check the recipient and send manually. The **You · copied** label records a clipboard action. Right-click a message for conversation, copy and mute actions. The addon can recover some restricted lines once WoW makes them readable again.
5. Use `/movnyk off` to stop new transfers, `/movnyk on` to resume and `/movnyk revoke` to withdraw consent.

To update the addon after playing, enable **Program → Updates → Update the addon when WoW closes** and save. Leave Movnyk running in the system tray. Once WoW exits, Movnyk backs up an older addon and installs its bundled copy. This option is off by default. You can still update manually or use CurseForge.

After opt-in, a visible color strip carries player names, selected messages including whispers, and chat position. It can appear in recordings. Translation is local by default after model downloads. Optional hybrid mode sends one line at a time to OpenAI using your own API key. Automatic refinement for /s and /y requires separate opt-in. Whispers, replies and conversation history stay local. History is off by default. This independent project has no Blizzard endorsement or guarantee of account safety.

[Посібник користувача](GUIDE.uk.md) · [Історія оновлень](https://github.com/AndriiVeremi/Movnyk/releases) · [Third-party notices](THIRD_PARTY.md) · [License](LICENSE) · [Report an issue without private chat or keys](https://github.com/AndriiVeremi/Movnyk/issues)
