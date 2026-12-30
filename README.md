<p align="center"><img src="desktop/mark.png" width="72" alt=""></p>
<h1 align="center">Movnyk</h1>
<p align="center"><strong>Переклад чату WoW Forever українською та іншими мовами</strong><br>Chat translation and multilingual replies for WoW Forever</p>

<p align="center"><a href="https://github.com/AndriiVeremi/Movnyk/releases/download/v2.0.0-beta.27/Movnyk-Setup.exe"><strong>Інсталятор Windows x64</strong></a> &nbsp; · &nbsp; <a href="https://github.com/AndriiVeremi/Movnyk/releases/download/v2.0.0-beta.27/Movnyk-portable.zip"><strong>Портативний ZIP</strong></a> &nbsp; · &nbsp; <a href="GUIDE.uk.md">Інструкція</a> &nbsp; · &nbsp; <a href="#english">English</a></p>

![Переклад повідомлень групи, гільдії та приватного чату над оригіналами](docs/images/chat.jpg)

## Як почати

Для звичайної гри встановіть [програму з Microsoft Store](https://apps.microsoft.com/detail/9NGX5C7RCMP1) та [аддон із CurseForge](https://www.curseforge.com/wow/addons/movnyk). Кожен магазин оновлює свою частину. Після оновлення аддона перезапустіть WoW. Версії в магазинах і на GitHub можуть відрізнятися.

Для тестування виберіть один із двох файлів нижче. Перед запуском закрийте іншу копію Movnyk. Архіви **Source code** на GitHub містять лише документацію, ілюстрації та ліцензії.

**Уже користуєтеся тестовою версією?** Якщо в налаштуваннях ще немає пункту **Також перевіряти тестові версії**, завантажте новий інсталятор вручну й запустіть його поверх попередньої версії. Для портативної копії [оновіть ZIP](GUIDE.uk.md#портативна-версія) та збережіть папку **Data**. Щоб дізнаватися про наступні тестові випуски, увімкніть цей пункт у розділі **Гра й оновлення** й збережіть зміни.

**[Movnyk-Setup.exe](https://github.com/AndriiVeremi/Movnyk/releases/download/v2.0.0-beta.27/Movnyk-Setup.exe)** містить програму й аддон для спільного тестування. Для оновлення наявної програми завантажте тільки інсталятор. Якщо аддон уже є з CurseForge, залиште його на місці. Переконайтеся, що інсталятор показує шлях до вашої папки `_forever_`. Він збереже копію попереднього аддона й оновить його разом із програмою. Після оновлення залишається одна остання перевірена резервна копія програми. [Як працює очищення](GUIDE.uk.md#оновлення-й-повернення-до-попередньої-версії). [Раніше опубліковані версії](https://github.com/AndriiVeremi/Movnyk/releases) можуть мати інший порядок запуску.

1. Закрийте WoW. Видаляти стару програму не потрібно. Якщо Movnyk завис, інсталятор запропонує завершити його. Спочатку збережіть чернетку. Перевірте [контрольну суму](https://github.com/AndriiVeremi/Movnyk/releases/download/v2.0.0-beta.27/SHA256SUMS.txt) завантаженого файлу. Інсталятор без цифрового підпису. Не вимикайте захист Windows.
2. В інсталяторі виберіть **Українська** (типово) або **English**. Під час оновлення можна зберегти поточні мови. Перевірте шлях `_forever_\Interface\AddOns\Movnyk`. Запустіть програму й гру у віконному режимі або у вікні на весь екран.
3. Movnyk запуститься в треї біля годинника. Під час першого входу в гру прочитайте запит і дозвольте передачу чату, якщо згодні. Перший запуск мовних моделей потребує інтернету.

**[Портативна версія](https://github.com/AndriiVeremi/Movnyk/releases/download/v2.0.0-beta.27/Movnyk-portable.zip)** працює без встановлення програми. Закрийте іншу копію Movnyk, розпакуйте весь ZIP у власну папку та запустіть **Movnyk.exe**. Якщо аддон відсутній або застарілий, скористайтеся пунктом **Налаштування → Гра й оновлення → Встановити аддон**. Профіль і моделі зберігаються окремо в **Data**. [Як додати аддон та оновлювати ZIP](GUIDE.uk.md#портативна-версія).

**Немає вкладки «Чат» біля мінікарти?** Перевірте версію аддона в **Налаштування → Гра й оновлення → Підключення** під час гри. Якщо аддон старіший, натисніть **Оновити аддон**, підтвердьте заміну й перезапустіть WoW. [Як залишити тільки переклад](GUIDE.uk.md#як-залишити-тільки-переклад).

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
- **Повтори.** Однакові репліки від одного гравця в тому самому каналі за 15 секунд об’єднуються з позначкою **×2**, **×3** тощо. Це діє в гільдії, загальних каналах з відомим номером та чаті поруч. Приватні, групові, рейдові й відновлені після бою повідомлення залишаються окремими.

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

**Щоб бачити лише переклад**, натисніть значок Movnyk біля мінікарти → **Чат** → **Тест перекладу**. Коли побачите переклад, натисніть **Лише переклад**. Вікно WoW зникне, а в Movnyk залишаться переклади без оригіналів і підказок. **Enter** тимчасово повертає чат WoW для введення. **Повернути чат WoW** скасовує цей вибір.

У розділі **Чат WoW** можна окремо вибрати **Без дублів** або **Сховати вікно**. У розділі **Оригінальний текст у Movnyk** можна показувати оригінал під перекладом, при наведенні, сховати його або залишити вибір програмі Windows. Для цього оновіть і програму, і аддон. **Shift + лівий клік** по значку ховає переклад і повертає чат WoW. Правий клік зупиняє передачу.

Натисніть значок Movnyk біля мінікарти → **Чат → Пересунути чат**. Перетягніть рамку в потрібне місце й потягніть за правий нижній кут, щоб змінити розмір. **Готово** зберігає положення у режимі **Вільно**, **Esc** скасовує зміни. Вікно відповіді залишається закритим.

## Короткі повідомлення

У прозорому чаті ніки виділені бірюзовим напівжирним шрифтом, а для сповіщень збережено золотий колір. Movnyk розгортає ігровий сленг перед перекладом. Наприклад, «Кикни каст» означає перервати заклинання, а «Кикни его из пати» — виключити гравця з групи. Знайомі ігрові терміни перекладаються за словником. Для решти тексту між російською й українською Bergamot використовує англійську як проміжну мову. Для уточнення коротких реплік Movnyk враховує до чотирьох повідомлень за останні 90 секунд в одному каналі або приватній розмові.

Movnyk розпізнає короткі репліки за словами й попередніми повідомленнями того самого гравця. Наприклад, **Still here?** перекладається з англійської як **Ще тут?** Завантаження нової мовної моделі не зупиняє переклад доступними моделями. Якщо для окремої репліки потрібна нова модель, переклад цієї репліки може з’явитися пізніше.

## Відповідайте своєю мовою

![Вибір гравця, переклад української відповіді німецькою та перевірка змісту](docs/images/reply.jpg)

**Клацніть нік** у прозорому чаті, щоб відкрити приватну відповідь з автоматичним вибором мови. Для подвійних ніків Movnyk готує команду `/cw Neri Frost Thanks!`. Щоб відповісти в той самий канал, клацніть нік правою кнопкою й виберіть **Відповісти**.

**Shift + клік** по перекладу у прозорому чаті готує приватну відповідь на кшталт `/w Alex-Realm Thanks!`. Звичайний клік по публічній репліці у вікні відповіді додає команду каналу та ім’я, наприклад `/p Alex, Thanks!` для групи або `/o Alex, Thanks!` для офіцерів. Щоб прибрати звертання, виберіть **Лише текст**.

Натисніть значок Movnyk біля годинника або виберіть **Відкрити відповідь** у меню біля мінікарти. Виберіть повідомлення гравця й напишіть відповідь. **Enter** запускає переклад і копіює результат. Після копіювання Movnyk повертає фокус у WoW, якщо гра доступна, і показує підказку про вставлення. Це можна вимкнути у **Налаштування → Відповіді**, щоб переглянути зворотний переклад. Перевірте канал і адресата. У порожній рядок WoW вставте текст через **Ctrl+V** й надішліть самостійно. **Esc** ховає вікно.

Правою кнопкою клацніть репліку у вікні відповіді, щоб скопіювати оригінал чи переклад, відповісти, відкрити розмову або приховати гравця. Скопійовані відповіді залишаються у списку з позначкою «Ви · скопійовано». Якщо ввімкнено запис історії, вони зберігаються й на диску.

Movnyk захищає від перекладу імена персонажа та останніх 50 співрозмовників. У **Відповідях** увімкніть пояснення скорочень, щоб бачити підказки до ігрових термінів, зокрема LF2M, AQ40 і BWL.

## Налаштування й дані

![Вибір української мови та локального перекладача в програмі](docs/images/prefs.jpg)

| Команда | Дія |
| --- | --- |
| `/movnyk` | Канали, вигляд перекладу та мова аддона |
| `/movnyk view dock` · `/movnyk view chat` | Показати переклад над чатом або поверх оригіналів |
| `/movnyk off` · `/movnyk on` | Очистити чергу й зупинити передачу або відновити її |
| `/movnyk revoke` | Відкликати згоду |
| `/movnyk recover off` | Вимкнути відновлення після бою |

Після згоди аддон відображає імена, вибрані повідомлення, зокрема приватні, і положення чату в кольоровій смужці. Її може захопити запис екрана. Програма зчитує смужку з активного вікна Forever. Локальний переклад працює на ПК, запис історії вимкнено за замовчуванням. У розділі **Уточнення через OpenAI** можна ввімкнути платні запити за власним ключем API. Автоматичне уточнення для /s та /y вмикається окремо. Історія, приватні повідомлення й відповіді залишаються на ПК. Подробиці у [правилах приватності](PRIVACY.md).

<a id="english"></a>
## English

For regular play, get the [Windows app from Microsoft Store](https://apps.microsoft.com/detail/9NGX5C7RCMP1) and the [WoW addon from CurseForge](https://www.curseforge.com/wow/addons/movnyk). Each updates separately. Restart WoW after updating the addon. Store versions may differ from GitHub test builds.

To try a test build, choose the installer or the portable ZIP. Close other copies of Movnyk first. GitHub’s **Source code** archives contain only documentation, images and licenses.

**Already testing?** If your settings have no option to check for test releases, download and run the installer over your current version. For the portable build, update the ZIP and keep your **Data** folder. Turn on **Include test releases** under **Program** and save your settings to get future test notifications.

**Movnyk translates free-form WoW Forever chat** in a Windows overlay. Pick a message to reply in the sender’s detected language. Check the translation before pasting it yourself. Detection can be wrong, especially for slang or short messages.

**Settings → Translation** offers three offline modes. **Fast** is the default. **Quality** translates directly between supported languages. **Smart** uses fast translation for English and direct translation for other supported pairs. For Quality or Smart, select **Download pack** (about 1.35 GB), wait for **Files verified**, then choose **Test translation** and **Save**.

The overlay shows player names in semibold cyan and keeps gold for alerts. Movnyk expands common WoW slang in nine languages before translating. The offline Russian–Ukrainian glossary handles familiar terms directly. Bergamot translates the remaining Russian–Ukrainian text via English. Short follow-ups can use up to four lines from the same channel or private conversation within 90 seconds.

Open **Movnyk → Chat** at the minimap and check **Test translation** first. **Translation only** hides the standard WoW chat window and original text in the overlay. Press **Enter** to type in WoW. **Restore WoW chat** reverses the shortcut. You can also set **WoW chat** and **Original text in Movnyk** independently. Update both the addon and Windows app for these controls. Shift + left click the icon to hide the overlay and restore WoW chat. Right-click to stop sharing.

Hold **Alt** and scroll over the overlay to review translations. **↓ Latest** shows the new message count. Release Alt to return to live chat. Hover over a translation to see the original. Right-click a message in the reply window → **Player language** to save a choice or return to **Automatic**. Choose **Translate again** to retry. Whispers and raid warnings have priority. Identical public, local and guild lines from the same player in the same channel within 15 seconds get a repeat count. You can disable hover tips and grouping under **Chat appearance**.

Click the Movnyk minimap icon → **Help** or enter `/movnyk help` for replies, commands and layout. The bottom middle button in addon settings cycles through background options. Use `/movnyk bg 75` for light shading across the entire rounded chat panel, 0 for solid black or 100 for clear. Use `/movnyk bg auto` to follow **Settings → Chat appearance → Chat background transparency** in Windows (default 100%). Adjust the slider, check the preview and save.

**[Portable ZIP](https://github.com/AndriiVeremi/Movnyk/releases/download/v2.0.0-beta.27/Movnyk-portable.zip)** is an alternative to setup. Close any running copy, extract the entire archive to a writable folder and run **Movnyk.exe**. Settings and models live in **Data**. If the addon is missing or outdated, use **Settings → Program → Install addon**. Both downloads include the current addon. Both builds are unsigned.

1. Close WoW and save any reply draft. Setup can stop a stuck Movnyk instance after confirmation. Run [Movnyk-Setup.exe](https://github.com/AndriiVeremi/Movnyk/releases/download/v2.0.0-beta.27/Movnyk-Setup.exe). The unsigned installer contains both the Windows companion and the addon. Update the companion even if CurseForge has already updated your addon. Choose **English** or **Українська** (default). Updates can keep your current languages. Confirm the Forever folder. Updates keep the newest verified app backup and remove earlier verified copies. Profiles, language models, modified folders and add-on backups are left alone. If setup missed the game, start Forever, click the Movnyk tray icon and use **Install addon** in the Movnyk chat window, then restart the game.
2. Movnyk starts in the system tray. Start WoW Forever in windowed or borderless mode. Review the sharing prompt. After consent, translations appear automatically over the game. Use **Settings → Translation → Languages for offline play → Prepare offline** to download Ukrainian, English and Russian models in advance (up to 130 MB). The default 20-second timer pauses while you are away from WoW. You can keep translations on screen in chat appearance settings.
3. Click the Movnyk minimap icon and select **Chat → Move chat**. If the Chat tab is missing, check **Settings → Program → Connection** while playing, choose **Update add-on** if offered and restart WoW. Drag the frame to move it or the bottom right corner to resize it. Click **Done** to save the **Custom** layout or press **Esc** to cancel.
4. Click the tray icon or select **Open reply** in the minimap menu. Click a player name in the overlay to open a whisper in the player’s language. For a two-word name the copied command looks like `/cw Neri Frost Thanks!`. Shift + click anywhere on a translation also works. Click a public message in the reply window to add its channel and player name (e.g. `/p Alex, Thanks!`), or select **Text only**. Then type your reply and press **Enter** to translate and copy. Focus returns to the game after copying if available. Check the recipient, paste into an empty chat field and send manually. Right-click a message for conversation, copy and mute actions. Copied replies stay in the conversation. The addon can recover some restricted lines once WoW makes them readable again.
5. Use `/movnyk off` to stop new transfers, `/movnyk on` to resume and `/movnyk revoke` to withdraw consent.

After opt-in, a visible color strip carries player names, selected messages including whispers, and chat position. It can appear in recordings. Translation is local by default after model downloads. Optional hybrid mode sends one line at a time to OpenAI using your own API key. Automatic refinement for /s and /y requires separate opt-in. Whispers, replies and conversation history stay local. History is off by default. This independent project has no Blizzard endorsement or guarantee of account safety.

[Посібник користувача](GUIDE.uk.md) · [Історія оновлень](https://github.com/AndriiVeremi/Movnyk/releases) · [Third-party notices](THIRD_PARTY.md) · [License](LICENSE) · [Report an issue without private chat or keys](https://github.com/AndriiVeremi/Movnyk/issues)
