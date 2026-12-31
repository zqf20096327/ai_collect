<div align="center">

<img src="docs/media/hero.webp" alt="Братан: домашний робот из старого пылесоса и телефона с разбитым экраном. Соберите такого же">

**[Шаги](#путь-по-шагам)** &nbsp;·&nbsp; **[Попробовать без робота](#попробовать-прямо-сейчас-без-робота)** &nbsp;·&nbsp; **[Как устроен](#как-он-устроен)** &nbsp;·&nbsp; **[Вопросы](#частые-вопросы)** &nbsp;·&nbsp; **[Видео](https://www.youtube.com/@andrey_explain)** &nbsp;·&nbsp; **[English](README.en.md)**

<br>

<a href="guide/01-chto-kupit.md"><img src="docs/media/card_1.webp" width="32%" alt="1. Что купить: около 80 долларов, список и чем заменить"></a> <a href="guide/podklyuchenie.md"><img src="docs/media/card_2.webp" width="32%" alt="2. Куда подключить: каждый провод на схеме"></a> <a href="guide/prompty.md"><img src="docs/media/card_3.webp" width="32%" alt="3. Что написать нейросети: готовые запросы"></a>

</div>

<br>

Летом это был обычный пылесос за 50 долларов. Теперь он встречает меня у двери, узнаёт в лицо, скучает по собаке, а ночью видит сны. Я не инженер и не программист: код написала нейросеть, я крутил отвёрткой. Здесь собраны **код, модели для печати, схемы, готовые запросы и все мои ошибки.**

**[Попробовать на компьютере](guide/00-bez-robota.md)** · **[Скачать весь проект в ZIP](https://github.com/explAIn-channel/bratan-robot/archive/refs/heads/main.zip)** · **[Инструкция по сборке](guide/README.md)**

> [!IMPORTANT]
> Перед покупкой прочитайте [требования к плате](guide/02-plata.md) и [меры безопасности](guide/bezopasnost.md). Моя сборка — Xiaomi STYTJ02YM с платой CRL-200S **v7** и Android с административным доступом. Для установки на плату уже нужен доступ для разработки. На другом железе совместимость не проверена.

<table>
<tr>
<td width="50%"><img src="docs/media/wake.gif" width="100%" alt="Робот просыпается"></td>
<td width="50%"><img src="docs/media/corridor.gif" width="100%" alt="Робот едет сам"></td>
</tr>
<tr>
<td align="center">Просыпается</td>
<td align="center">Ездит сам, без пульта</td>
</tr>
<tr>
<td><img src="docs/media/taffy.gif" width="100%" alt="Робот и корги"></td>
<td><img src="docs/media/glow.gif" width="100%" alt="Подсветка меняет цвет"></td>
</tr>
<tr>
<td align="center">Дружит с собакой</td>
<td align="center">Светом показывает: слушаю, думаю, говорю</td>
</tr>
</table>

## Путь по шагам

Каждый шаг — отдельная страница: что нужно, команды, как проверить и что делать, если не вышло. **Идите по порядку и не переходите дальше, пока проверка не пройдена.**

<table>
<tr>
<td width="33%" valign="top"><a href="guide/00-bez-robota.md"><img src="guide/img/mini/00.webp" width="270" alt="Шаг 0. Без робота"></a><br><b><a href="guide/00-bez-robota.md">Шаг 0. Без робота</a></b><br><sub>15 минут</sub><br>Робот ездит по выдуманной квартире прямо у вас на экране</td>
<td width="33%" valign="top"><a href="guide/01-chto-kupit.md"><img src="guide/img/mini/01.webp" width="270" alt="Шаг 1. Что купить"></a><br><b><a href="guide/01-chto-kupit.md">Шаг 1. Что купить</a></b><br><sub>неделя на поиск</sub><br>Какой пылесос искать и какой не брать ни за что</td>
<td width="33%" valign="top"><a href="guide/02-plata.md"><img src="guide/img/mini/02.webp" width="270" alt="Шаг 2. Проверить плату"></a><br><b><a href="guide/02-plata.md">Шаг 2. Проверить плату</a></b><br><sub>1–2 часа</sub><br>Проверка доступа и копия разделов</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="guide/03-programma-na-platu.md"><img src="guide/img/mini/03.webp" width="270" alt="Шаг 3. Своя программа"></a><br><b><a href="guide/03-programma-na-platu.md">Шаг 3. Своя программа</a></b><br><sub>30 минут</sub><br>Плата слушается вас, а не завода</td>
<td width="33%" valign="top"><a href="guide/04-pervaya-poezdka.md"><img src="guide/img/mini/04.webp" width="270" alt="Шаг 4. Первая поездка"></a><br><b><a href="guide/04-pervaya-poezdka.md">Шаг 4. Первая поездка</a></b><br><sub>час</sub><br>Десять сантиметров, но сам</td>
<td width="33%" valign="top"><a href="guide/05-razborka.md"><img src="guide/img/mini/05.webp" width="270" alt="Шаг 5. Разобрать"></a><br><b><a href="guide/05-razborka.md">Шаг 5. Разобрать</a></b><br><sub>один вечер</sub><br>Что оставить, а что выбросить</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="guide/06-telefon.md"><img src="guide/img/mini/06.webp" width="270" alt="Шаг 6. Телефон"></a><br><b><a href="guide/06-telefon.md">Шаг 6. Телефон</a></b><br><sub>2 часа</sub><br>Голова, глаза и мордочка корги</td>
<td width="33%" valign="top"><a href="guide/07-mozg.md"><img src="guide/img/mini/07.webp" width="270" alt="Шаг 7. Подружить их"></a><br><b><a href="guide/07-mozg.md">Шаг 7. Подружить их</a></b><br><sub>час</sub><br>Настройки, ключи и модели на телефоне</td>
<td width="33%" valign="top"><a href="guide/08-korpus.md"><img src="guide/img/mini/08.webp" width="270" alt="Шаг 8. Корпус"></a><br><b><a href="guide/08-korpus.md">Шаг 8. Корпус</a></b><br><sub>4–6 дней печати</sub><br>25 деталей и клей</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="guide/09-karta.md"><img src="guide/img/mini/09.webp" width="270" alt="Шаг 9. Карта дома"></a><br><b><a href="guide/09-karta.md">Шаг 9. Карта дома</a></b><br><sub>полчаса</sub><br>Робот знает, где кухня</td>
<td width="33%" valign="top"><a href="guide/10-ushi.md"><img src="guide/img/mini/10.webp" width="270" alt="Шаг 10. Уши"></a><br><b><a href="guide/10-ushi.md">Шаг 10. Уши</a></b><br><sub>вечер</sub><br>Слышит через комнату и понимает, откуда позвали</td>
<td width="33%" valign="top"><a href="guide/11-glaza-i-golos.md"><img src="guide/img/mini/11.webp" width="270" alt="Шаг 11. Глаза и голос"></a><br><b><a href="guide/11-glaza-i-golos.md">Шаг 11. Глаза и голос</a></b><br><sub>вечер</sub><br>Видит, узнаёт и отвечает</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="guide/12-harakter.md"><img src="guide/img/mini/12.webp" width="270" alt="Шаг 12. Характер"></a><br><b><a href="guide/12-harakter.md">Шаг 12. Характер</a></b><br><sub>вся жизнь</sub><br>Сам решает, чем заняться. И видит сны</td>
<td width="33%" valign="top"><a href="guide/grabli.md"><img src="guide/img/mini/14.webp" width="270" alt="Все грабли"></a><br><b><a href="guide/grabli.md">Все грабли</a></b><br>Что сломалось у меня, чтобы не ломалось у вас</td>
<td width="33%" valign="top"><a href="guide/bezopasnost.md"><img src="guide/img/mini/13.webp" width="270" alt="Безопасность"></a><br><b><a href="guide/bezopasnost.md">Безопасность</a></b><br>Прочитать до отвёртки</td>
</tr>
</table>

> [!TIP]
> **Не обязательно делать всё.** Хватит шагов 1–4, и у вас машинка, которая ездит по команде с компьютера. Шаги 5–9 — робот, который знает дом. Уши, глаза и характер можно добавить потом.

## Попробовать прямо сейчас, без робота

Мозг робота запускается на обычном компьютере. Он сам прокладывает дорогу через двери выдуманной квартиры:

<img src="docs/media/demo_trip.gif" width="640" alt="Робот едет из зала на кухню по карте выдуманной квартиры">

На Linux или macOS с Python 3 выполните команды ниже. Для **[Windows есть отдельный блок](guide/00-bez-robota.md#windows-powershell)**.

```bash
git clone https://github.com/explAIn-channel/bratan-robot
cd bratan-robot/brain
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-demo.txt
.venv/bin/python -m demo --to кухня --out trip.gif
```

Когда робот вернётся на базу, откройте `brain/trip.gif`. Можно и [самому порулить с клавиатуры](guide/00-bez-robota.md#попробовать-за-рулём).

## Как он устроен

<img src="guide/img/07.jpg" alt="Три этажа: внизу плата, выше телефон, над ними облако большой нейросети">

| Этаж | Что это | За что отвечает |
|---|---|---|
| ☁️ **Большая нейросеть** | в интернете, около 2 \$ в месяц | чего он хочет и что сказать |
| 📱 **Телефон** | старый Android | глаза, уши, память, дорога |
| ⚙️ **Плата пылесоса** | родная, с моей программой | колёса, база и остановка, если пропала связь |

Большая нейросеть не рулит колёсами. Она говорит «хочу на кухню», а дорогу ищет обычная программа. За датчики и остановку при потере связи отвечает плата. За первой поездкой обязательно следите сами.

Архитектура, протоколы, порты и тесты — в [docs/kak-rabotaet.md](docs/kak-rabotaet.md).

## Что в папках

| Папка | Что внутри |
|---|---|
| [`guide/`](guide/README.md) | **инструкция по шагам, схемы, запросы** |
| [`vacuum/`](vacuum) | сделать копию разделов и поставить программу на плату |
| [`board/`](board) | программа для платы: колёса, лидар, датчики |
| [`phone/`](phone) | Ubuntu на телефоне одной командой |
| [`face/`](face) | приложение: мордочка, камера, микрофон |
| [`brain/`](brain) | мозг: дорога, зрение, голос, память, характер |
| [`ears/`](ears) | прошивка микрофонов |
| [`body/`](body) | корпус: 25 деталей для 3D-принтера |
| [`training/`](training) | как обучалась нейросеть езды |

## Частые вопросы

<details>
<summary><b>Я не умею программировать. Получится?</b></summary>
<br>

Я тоже не умею. Откройте папку проекта в помощнике вроде Claude Code или Codex и отправьте [второй запрос](guide/prompty.md#2-начать-работу-с-проектом). Он прочитает инструкцию и поведёт вас по шагам.
</details>

<details>
<summary><b>Сколько это стоит на самом деле?</b></summary>
<br>

У меня вышло около 80 долларов: пылесос за 50 долларов, пластик и мелочь. Телефон лежал дома, а принтер в эту сумму не входит. В [списке покупок](guide/01-chto-kupit.md#список) можно прикинуть стоимость по деталям. Облачные сервисы оплачиваются отдельно, у меня выходило около 2 долларов в месяц.
</details>

<details>
<summary><b>У меня другой пылесос</b></summary>
<br>

Я проверял только [одну конфигурацию](guide/01-chto-kupit.md#какой-пылесос-искать). Лидара и похожего корпуса недостаточно. Для сравнения характеристик есть [готовый запрос](guide/prompty.md#3-пылесос-другой-модели).
</details>

<details>
<summary><b>Нет 3D-принтера</b></summary>
<br>

Начните без корпуса: телефон закрепляется прямо на крышке пылесоса, я сам так и начинал. Печать на заказ стоит примерно 200 \$.
</details>

<details>
<summary><b>Он будет пылесосить?</b></summary>
<br>

Нет. Турбину и щётки я вынул: на их месте телефон, вентилятор и новый характер.
</details>

<details>
<summary><b>Куда уходят мои фотографии и разговоры?</b></summary>
<br>

Карта, память и лица остаются на телефоне. Большой нейросети уходит короткий рассказ о том, что происходит, и иногда кадр. Речь разбирает сервис, который подключаете вы сами. Подробнее — [безопасность](guide/bezopasnost.md).
</details>

## Честно

- Робот **не видит лестниц**. Ему нужен ровный пол.
- Он ошибается: у него в памяти было семь холодильников и четырнадцать кроватей.
- Всё настроено на одного робота. На другом железе часть чисел придётся измерить заново, в шагах написано как.
- Скрипты для телефона и пылесоса повторяют то, что стоит у меня, но другие люди их пока не проверяли. Вы можете быть первым.
- Плату пылесоса можно испортить навсегда. **Восьмую версию (v8) не открывайте.**

## Застряли или собрали

Напишите в [Issues](https://github.com/explAIn-channel/bratan-robot/issues): что делали, что увидели, какой пылесос и телефон. Не прикладывайте ключи, карты дома или полные логи. А фото готовых роботов очень жду!

---

<div align="center">

Авторские материалы — [MIT](LICENSE). У сторонних компонентов свои условия. &nbsp;·&nbsp; [Чужое, что здесь использовано](THIRD_PARTY_NOTICES.md)

Если пригодилось, поставьте ⭐: так проект найдут другие.

</div>
