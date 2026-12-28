<p align="center"><img src="franya_avatar.png" width="220" alt="Франя"></p>

<p align="center"><b>Українська</b> · <a href="README_EN.md">English</a></p>

# Франя: саркастична українська озвучка для робота-пилососа

Прибирає, театрально зітхає, хихоче та коментує ваш спосіб життя. Низький жіночий голос, 198 фраз українською, без матюків, але з характером.

> «Франя йде прибирати. А ти лежи, лежи. Диван сам себе не продавить.»
>
> «Бак для води знято. Роздягаєш мене, а потім навіть не дзвониш.»
>
> «Штучний інтелект увімкнено. Природного в цій хаті я так і не дочекалася.»

**[Послухати приклад](franya_demo.ogg)** · [Усі фрази](frazy.txt) · [Завантажити пакет](franya.tar.gz)

## Для яких моделей

Пакет зроблено для **Xiaomi Robot Vacuum S10+** (`dreame.vacuum.r2211o`).

Формат такий самий, як в інших пакетів для `dreame.vacuum.*`, тож може запрацювати й на них, але це не перевірено. Для моделей `roborock.*`, `xiaomi.vacuum.*` та `ijai.*` пакет не підходить.

## Дані пакета

| Поле | Значення |
|---|---|
| URL | `https://raw.githubusercontent.com/mobile-part/franya-voice/main/franya.tar.gz` |
| Код мови | `UK` |
| MD5 | `06a5aecb29d35633fedb689db010cf49` |
| Розмір | `12035976` |

## Встановлення

Перед початком поставте пилосос на базу й перевірте, що він підключений до Wi-Fi. Вистачить **одного** зі способів.

### Спосіб 1. Home Assistant, інтеграція Dreame Vacuum

1. Встановіть [Dreame Vacuum](https://github.com/Tasshack/dreame-vacuum) через HACS і додайте свій пилосос.
2. Відкрийте **Інструменти розробника → Дії** й увімкніть **режим YAML**.
3. Вставте код, замінивши `vacuum.your_robot` на свій пилосос:

```yaml
action: dreame_vacuum.vacuum_install_voice_pack
target:
  entity_id: vacuum.your_robot
data:
  lang_id: UK
  url: https://raw.githubusercontent.com/mobile-part/franya-voice/main/franya.tar.gz
  md5: 06a5aecb29d35633fedb689db010cf49
  size: 12035976
```

4. Натисніть **Виконати дію**.

### Спосіб 2. Home Assistant, інтеграція Xiaomi Miot

Те саме місце, але інший код:

```yaml
action: xiaomi_miot.set_miot_property
data:
  entity_id: vacuum.your_robot
  siid: 7
  piid: 4
  value: '{"id":"UK","url":"https://raw.githubusercontent.com/mobile-part/franya-voice/main/franya.tar.gz","md5":"06a5aecb29d35633fedb689db010cf49","size":12035976}'
```

### Спосіб 3. Комп'ютер без Home Assistant

Потрібні [Python](https://www.python.org/downloads/), IP пилососа та його токен. Токен можна отримати програмою [Xiaomi Cloud Tokens Extractor](https://github.com/PiotrMachowski/Xiaomi-cloud-tokens-extractor).

1. Завантажте [install.py](install.py).
2. У терміналі, у теці з файлом, виконайте:

```
pip install python-miio
python install.py
```

3. Введіть IP і токен. Скрипт надішле команду й покаже, що відповів пилосос.

**Токен нікому не показуйте:** з ним пилососом можна керувати у вашій мережі.

### Спосіб 4. Valetudo

Відкрийте веб-інтерфейс пилососа: **Robot Settings → Misc Settings → Voice packs**. Введіть URL, код мови, MD5 (поле Hash) і розмір із таблиці вище та натисніть **Set Voice Pack**.

## Перевірка

Зачекайте кілька хвилин і запустіть прибирання. Має пролунати: «Франя йде прибирати…»

## Якщо не працює

- **Говорить старим голосом.** Зачекайте ще кілька хвилин, поставте пилосос на базу й повторіть встановлення.
- **Мовчить.** Перевірте гучність у застосунку Xiaomi Home.
- **Не завантажує.** MD5 і розмір мають точно збігатися з таблицею.

## Як повернути стандартний голос

Виберіть будь-яку мову озвучки в застосунку Xiaomi Home.

## Важливо

- Проєкт неофіційний і не пов'язаний із Xiaomi чи Dreame. Встановлюєте на власний ризик.
- Голос синтезовано за допомогою ШІ (Gemini).
- Автор писав фрази під себе. Якщо ви не електронік і не лагодите машини, просто поспівчувайте йому.
