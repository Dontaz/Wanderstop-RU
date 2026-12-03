<div align="center">

# Русификатор для игры «Wanderstop»

![banner](img/banner_anim.avif)

[![Steam Store Game](https://img.shields.io/badge/%D0%98%D0%B3%D1%80%D0%B0%20%D0%B2%20-%20Steam%20-%20Wanderstop?style=flat&logo=steam&logoColor=%23004B8D&label=%D0%A1%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D0%B0%20%D0%B8%D0%B3%D1%80%D1%8B%20%D0%B2&labelColor=%23FFFFFF&color=%23004B8D)](https://store.steampowered.com/app/1299460/Wanderstop/)
[![MIT License](https://img.shields.io/badge/%D0%9B%D0%B8%D1%86%D0%B5%D0%BD%D0%B7%D0%B8%D1%8F%20-%20MIT%20-%203?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0iaXNvLTg4NTktMSI%2FPg0KPCFET0NUWVBFIHN2ZyBQVUJMSUMgIi0vL1czQy8vRFREIFNWRyAxLjEvL0VOIiAiaHR0cDovL3d3dy53My5vcmcvR3JhcGhpY3MvU1ZHLzEuMS9EVEQvc3ZnMTEuZHRkIj4NCjxzdmcgZmlsbD0iIzAwMDAwMCIgaGVpZ2h0PSI4MDBweCIgd2lkdGg9IjgwMHB4IiB2ZXJzaW9uPSIxLjEiIGlkPSJDYXBhXzEiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyIgeG1sbnM6eGxpbms9Imh0dHA6Ly93d3cudzMub3JnLzE5OTkveGxpbmsiIA0KCSB2aWV3Qm94PSIwIDAgMjI0LjcyNiAyMjQuNzI2IiB4bWw6c3BhY2U9InByZXNlcnZlIj4NCjxwYXRoIGQ9Ik0yMjMuNjEyLDEwOS41ODZMMTkwLjUsMzUuNzUyYy0wLjAwMS0wLjAwMi0wLjAwMi0wLjAwNC0wLjAwMy0wLjAwNmwtMC4wNDMtMC4wOTZjLTAuMTExLTAuMjQ3LTAuMjQzLTAuNDc5LTAuMzg5LTAuNw0KCWMtMC4wMzktMC4wNi0wLjA4Ni0wLjExNC0wLjEyNy0wLjE3MWMtMC4xMzEtMC4xODItMC4yNzItMC4zNTMtMC40MjQtMC41MTRjLTAuMDYtMC4wNjMtMC4xMjEtMC4xMjUtMC4xODQtMC4xODUNCgljLTAuMTY4LTAuMTU5LTAuMzQ1LTAuMzA2LTAuNTMzLTAuNDRjLTAuMDQ5LTAuMDM2LTAuMDk0LTAuMDc2LTAuMTQ1LTAuMTFjLTAuMjM2LTAuMTU2LTAuNDg2LTAuMjktMC43NDYtMC40MDUNCgljLTAuMDc0LTAuMDMzLTAuMTUxLTAuMDU3LTAuMjI3LTAuMDg2Yy0wLjIwNC0wLjA3OC0wLjQxMS0wLjE0My0wLjYyNS0wLjE5NGMtMC4wODgtMC4wMjEtMC4xNzUtMC4wNDItMC4yNjQtMC4wNTgNCgljLTAuMjkzLTAuMDU0LTAuNTkxLTAuMDktMC44OTYtMC4wOWgtNTguNDI4Yy0xLTMuMTExLTIuOTQzLTUuNzk0LTUuNDg1LTcuNzM3di03LjI2MmMwLTIuNzYxLTIuMjM5LTUtNS01aC05LjMzNA0KCWMtMi43NjEsMC01LDIuMjM5LTUsNXY3LjM4MWMtMi40NjUsMS45MzMtNC4zNDcsNC41NzItNS4zMjYsNy42MTlIMzguNzM0Yy0wLjMwNSwwLTAuNjAyLDAuMDM3LTAuODk2LDAuMDkNCgljLTAuMDksMC4wMTYtMC4xNzYsMC4wMzctMC4yNjQsMC4wNThjLTAuMjE0LDAuMDUxLTAuNDIyLDAuMTE2LTAuNjI1LDAuMTk0Yy0wLjA3NiwwLjAyOS0wLjE1MywwLjA1My0wLjIyNywwLjA4Ng0KCWMtMC4yNiwwLjExNS0wLjUxLDAuMjQ4LTAuNzQ2LDAuNDA1Yy0wLjA1MSwwLjAzNC0wLjA5NiwwLjA3NC0wLjE0NSwwLjExYy0wLjE4OCwwLjEzNC0wLjM2NSwwLjI4LTAuNTMzLDAuNDQNCgljLTAuMDY0LDAuMDYtMC4xMjQsMC4xMjItMC4xODUsMC4xODVjLTAuMTUzLDAuMTYxLTAuMjkzLDAuMzMzLTAuNDI0LDAuNTE0Yy0wLjA0MiwwLjA1OC0wLjA4OCwwLjExMi0wLjEyNywwLjE3MQ0KCWMtMC4xNDYsMC4yMjEtMC4yNzgsMC40NTMtMC4zODksMC43bC0wLjA0MywwLjA5NmMtMC4wMDEsMC4wMDItMC4wMDIsMC4wMDQtMC4wMDMsMC4wMDZMMC44OTcsMTA5Ljg0OA0KCUMwLjMzNSwxMTAuNjU3LDAsMTExLjYzNiwwLDExMi42OTZjMCwyMS4zNTgsMTcuMzc2LDM4LjczNCwzOC43MzQsMzguNzM0YzIxLjM1OCwwLDM4LjczNC0xNy4zNzYsMzguNzM0LTM4LjczNA0KCWMwLTEuMDYtMC4zMzQtMi4wMzgtMC44OTctMi44NDdMNDYuNDU2LDQyLjY5Nmg1MC45ODZjMS4wMDcsMi45MDUsMi44MzEsNS40MjQsNS4yMDQsNy4yODZ2MTI1LjM4MUg1OC4zMDgNCgljLTEuODcxLDAtMy41ODYsMS4wNDUtNC40NDQsMi43MDhMNDAuMTEsMjA0LjczOGMtMC43OTksMS41NS0wLjczMywzLjQwNSwwLjE3NCw0Ljg5NGMwLjkwOCwxLjQ4OSwyLjUyNSwyLjM5OCw0LjI3LDIuMzk4aDEzNS41MTkNCgljMC4wMDYtMC4wMDEsMC4wMTIsMCwwLjAyLDBjMi43NjEsMCw1LTIuMjM5LDUtNWMwLTAuOTgtMC4yODItMS44OTQtMC43NjktMi42NjVsLTEzLjU2My0yNi4yOTQNCgljLTAuODU4LTEuNjYzLTIuNTczLTIuNzA4LTQuNDQ0LTIuNzA4SDEyMS45OFY1MC4xMDFjMi40NDktMS44NzMsNC4zMzQtNC40MzYsNS4zNjMtNy40MDVoNTAuODI4bC0zMC40NzUsNjcuOTU0DQoJYy0wLjAwOCwwLjAxOC0wLjAxMiwwLjAzNi0wLjAyLDAuMDU0Yy0wLjAyMywwLjA1NC0wLjA0LDAuMTEtMC4wNjIsMC4xNjVjLTAuMDksMC4yMjktMC4xNjIsMC40NjMtMC4yMTcsMC42OTkNCgljLTAuMDE0LDAuMDYyLTAuMDMyLDAuMTIyLTAuMDQ0LDAuMTg0Yy0wLjA1NSwwLjI4Ny0wLjA4MywwLjU3Ni0wLjA4NywwLjg2NmMwLDAuMDI3LTAuMDA4LDAuMDUxLTAuMDA4LDAuMDc4DQoJYzAsMjEuMzU4LDE3LjM3NiwzOC43MzQsMzguNzM0LDM4LjczNHMzOC43MzQtMTcuMzc2LDM4LjczNC0zOC43MzRDMjI0LjcyNiwxMTEuNTE0LDIyNC4yOTgsMTEwLjQ0MiwyMjMuNjEyLDEwOS41ODZ6DQoJIE02NC42NDYsMTA3LjY5NkgxMi44MjJsMjUuOTEyLTU3Ljc4MUw2NC42NDYsMTA3LjY5NnogTTExOC4yMjYsMzcuNTNjMCwzLjIxNy0yLjYxNyw1LjgzMy01LjgzMyw1LjgzMw0KCWMtMy4yMTcsMC01LjgzNC0yLjYxNy01LjgzNC01LjgzM2MwLTMuMjE3LDIuNjE3LTUuODMzLDUuODM0LTUuODMzQzExNS42MDksMzEuNjk2LDExOC4yMjYsMzQuMzEzLDExOC4yMjYsMzcuNTN6IE0xNTkuOTgsMTA3LjY5Ng0KCWwyNS45MTMtNTcuNzgxbDI1LjkxMiw1Ny43ODFIMTU5Ljk4eiIvPg0KPC9zdmc%2B&labelColor=white&color=CC2F87)](https://github.com/Dontaz/Wanderstop-RU/blob/main/LICENSE)
[![Boosty](https://img.shields.io/badge/Boosty%20-%20Boosty%20-%20Boosty?style=flat&logo=boosty&logoColor=orange&label=%D0%9F%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D1%82%D1%8C%20%D0%BD%D0%B0&labelColor=white&color=orange)](https://boosty.to/dontaz)
[![DonationAlerts](https://img.shields.io/badge/%D0%9F%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D1%82%D1%8C%20%D0%BD%D0%B0%20-%20Donation%20Alerts%20-%20DonationAlerts?style=flat&labelColor=white&color=orange)](https://www.donationalerts.com/r/dontaz)
![GitHub Downloads](https://img.shields.io/github/downloads/Dontaz/Wanderstop-RU/total?style=flat&label=%D0%A1%D0%BA%D0%B0%D1%87%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D0%B9%20%D1%81%20GitHub&labelColor=white&color=green)
![Total Downloads](https://img.shields.io/badge/%D0%9E%D0%B1%D1%89%D0%B5%D0%B5%20%D0%BA%D0%BE%D0%BB%D0%B8%D1%87%D0%B5%D1%81%D1%82%D0%B2%D0%BE%20%D1%81%D0%BA%D0%B0%D1%87%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D0%B9%20-%20>1767%20-%20Total%20Downloads?style=flat&labelColor=white&color=purple)
[![Latest Version](https://img.shields.io/github/v/tag/Dontaz/Wanderstop-RU?sort=date&display_name=tag&style=flat&logo=wikibooks&logoColor=FF4B00&label=%D0%9F%D0%BE%D1%81%D0%BB%D0%B5%D0%B4%D0%BD%D1%8F%D1%8F%20%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F&labelColor=white&color=FF4B00)](https://github.com/Dontaz/Wanderstop-RU/releases/latest)

</div>

<div align="center">
	<a href="https://github.com/Dontaz/Wanderstop-RU/releases/latest">
		<img src="https://img.shields.io/badge/%D0%9F%D0%B5%D1%80%D0%B5%D0%B9%D1%82%D0%B8%20%D0%BD%D0%B0%20-%20%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D1%83%20%D1%81%D0%BA%D0%B0%D1%87%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F%20-%20?style=flat&logo=github&logoColor=black&labelColor=white&color=darkgreen" width="450px">
	</a>
</div>

## Содержание

- [Русификатор для игры «Wanderstop»](#русификатор-для-игры-wanderstop)
	- [Содержание](#содержание)
	- [Описание](#описание)
	- [Ссылки на скачивание автоматического установщика](#ссылки-на-скачивание-автоматического-установщика)
	- [Ссылки на скачивание архива для установки вручную](#ссылки-на-скачивание-архива-для-установки-вручную)
	- [Инструкция по установке через автоматический установщик](#инструкция-по-установке-через-автоматический-установщик)
	- [Инструкция по установке вручную через архив](#инструкция-по-установке-вручную-через-архив)
	- [Инструкция по обновлению или замене перевода](#инструкция-по-обновлению-или-замене-перевода)
	- [Инструкция по удалению перевода](#инструкция-по-удалению-перевода)
	- [Инструкцию по возврату английского языка в игру](#инструкцию-по-возврату-английского-языка-в-игру)
	- [Пример перевода](#пример-перевода)
	- [Прогресс перевода](#прогресс-перевода)
	- [Дисклеймер](#дисклеймер)

## Описание

Перевод интерфейса, диалогов и всего остального в игре «Wanderstop» от студии Ivy Road. Подобраны шрифты. Любителям сюжета и хороших переводов рекомендую подождать версию 1.1, когда будет закончена редактура текста. Русификатор создан [мной](https://github.com/Dontaz) и никак не связан с официальными разработчиками игры.

Сообщить об ошибке в переводе: [**ТУТ** (Google Форма)](https://forms.gle/tLcmSh2HMBvBKbaq8)

> [!tip]
> Если после установки через автоматический установщик перевёлся только интерфейс, а персонажи всё ещё говорят не на русском — установщику не хватило прав для замены файлов игры.
> - **Исправление:**
>   1. Посто запустите установку заново, но ↓
>   2. Нажмите на файл установщика «*.exe*» правой кнопкой мыши.
>   3. Выберите «Запуск от имени администратора» и заново установите русификатор.
>   4. Теперь весь текст в игре должен быть переведён.
> 	5. В крайнем случае попробуйте установку через архив.

## Ссылки на скачивание автоматического установщика

- [**Скачать с GitHub**](https://github.com/Dontaz/Wanderstop-RU/releases/latest)
- [**Скачать с Яндекс Диск**](https://disk.yandex.ru/d/4GvPyBNJ2LMPUg)
- [**Скачать с Google Drive**](https://drive.google.com/file/d/1eV2cdLMjo4Nn1wzWeQEQb_q1VF4k_fl3/view?usp=sharing)
- [**Скачать с Zone of Games**](https://www.zoneofgames.ru/games/wanderstop/files/10133.html) *(Убедитесь, что версия на сайте совпадает с той, что указана в [виджете наверху](https://img.shields.io/github/v/release/Dontaz/Wanderstop-RU?sort=date&display_name=tag&style=flat&logo=wikibooks&logoColor=FF4B00&label=%D0%9F%D0%BE%D1%81%D0%BB%D0%B5%D0%B4%D0%BD%D1%8F%D1%8F%20%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F&labelColor=white&color=FF4B00). На сайте файл проходит длительную модерацию от одного до двух дней и версия может быть не самой новой)*

## Ссылки на скачивание архива для установки вручную

- [**Скачать с GitHub**](https://github.com/Dontaz/Wanderstop-RU/releases/latest)
- [**Скачать с Яндекс Диск**](https://disk.yandex.ru/d/Dap7ZKiqcXQkfg)
- [**Скачать с Google Drive**](https://drive.google.com/file/d/1j5Bb1M0YtU4exklmrEVSYg2HGBoBTTvl/view?usp=sharing)

## Инструкция по установке через автоматический установщик

- Скачать файл с расширением «.exe» по любой из ссылок в секции «Ссылки на скачивание автоматического установщика»;
- Запустить .exe файл;
- Нажмите «Далее» снизу окна установщика;
- Проверьте, верный ли указан путь к вашей игре. Если путь неверен – укажите правильный путь к вашей игре;
- Когда вы убедились, что путь к вашей игре верен – нажмите «Далее» внизу окна установщика;
- Нажмите кнопку «Установить» внизу окна установщика;
- Установка завершена, нажмите «Завершить» внизу окна установщика;
- Готово, можно запускать игру.

## Инструкция по установке вручную через архив

- Скачать файл с расширением «.zip» по любой из ссылок в секции «Ссылки на скачивание архива для установки вручную;
- Открыть архив и перенести папку «TheClearing» из архива в основную папку с игрой (в этой папке находится файл «clearing.exe»);
- При переносе нужно подтвердить замену файлов;
- Готово, можно запускать игру.

## Инструкция по обновлению или замене перевода

- **Если у вас мой перевод и вы хотите его обновить:**
  - Если устанавливаете новую версию с помощью автоматического установщика:
	- Скачиваете автоматический установщик с новой версией;
	- Выполняете по пунктам инструкцию по установке через автоматический установщик;
	- Автоматический установщик сам заменит старую версию новой.
  - Если устанавливаете новую версию вручную из архива:
	- Скачиваете архив для установки вручную с новой версией;
	- Перенесите папку «TheClearing» из архива в основную папку с игрой (в этой папке находится файл «clearing.exe»);
	- Выполните копирование с заменой новым файлом.
- **Если вы хотите заменить русификатор от другого переводчика моим переводом:**
  - Если у вас перевод от других переводчиков:
	- Выполнить удаление другого перевода по инструкции переводчика этого перевода или ↓
	- Перейти в папку «Paks» по пути «\Wanderstop\TheClearing\Content\» и удалить оттуда все файлы и папки КРОМЕ файла «TheClearing-WindowsNoEditor.pak» (который весит около 10.6 ГБ);
	- Перейти в папку «Dialogue» по пути «\Wanderstop\TheClearing\Content\Data\» и удалить оттуда все файлы (20 штук) с расширением «.csv»;
	- Желательно, но не обязательно — сделать проверку целостности файлов игры в Steam:
    	- Зайти в библиотеку Steam;
    	- Правой кнопкой мыши щёлкнуть по игре в списке;
    	- Зайти в «Свойства» (Properties);
    	- В появившемся окне выбрать «Установленные файлы» (Installed Files);
    	- Нажать на кнопку «Проверить целостность файлов игры» (Verify integrity of game files);
    	- Дождаться, когда Steam проверит и докачает недостающие файлы.
	- Выбрать желаемый способ установки моего перевода (через автоматический установщик или вручную архивом) и следовать инструкции этого способа.
- **Если вы хотите заменить мой русификатор (перевод) другим от других переводчиков:**
  - Удалить мой русификатор по инструкции из секции «[Инструкция по удалению перевода](#инструкция-по-удалению-перевода)»;
  - Желательно, но не обязательно — сделать проверку целостности файлов игры в Steam:
    - Зайти в библиотеку Steam;
    - Правой кнопкой мыши щёлкнуть по игре в списке;
    - Зайти в «Свойства» (Properties);
    - В появившемся окне выбрать «Установленные файлы» (Installed Files);
    - Нажать на кнопку «Проверить целостность файлов игры» (Verify integrity of game files);
    - Дождаться, когда Steam проверит и докачает недостающие файлы.
  - Установить перевод от других переводчиков по их инструкции.

## Инструкция по удалению перевода

- **У вас мой перевод, который вы установили ручным способом через архив:**
  - Перейти в папку «Paks» по пути «\Wanderstop\TheClearing\Content\» и удалить оттуда файл «Wanderstop_RussianLanguage_P.pak»;
  - Выберите своё:
    - Если нужно вернуть английский язык в игру:
      - Перейти в папку «Dialogue» по пути «\Wanderstop\TheClearing\Content\Data\» и удалить оттуда все файлы (20 штук) с расширением «.csv»;
      - Перейти в секцию «[Инструкцию по возврату английского языка в игру](#инструкцию-по-возврату-английского-языка-в-игру) и выполнить необходимые действия по инструкции».
    - Если вы собираетесь удалить игру, то дополнительных действий не требуется.

- **У вас мой перевод, который вы установили через автоматический установщик:**
  - Перейти в папку «Удаление русификатора», которая находится в основной папке с игрой (в этой папке находится файл «clearing.exe») и запустить файл «unins000.exe»;
  - Выберите своё:
    - Если нужно вернуть английский язык в игру, то перейдите в секцию «[Инструкцию по возврату английского языка в игру](#инструкцию-по-возврату-английского-языка-в-игру)».
    - Если вы собираетесь удалить игру, то дополнительных действий не требуется.

## Инструкцию по возврату английского языка в игру

- Удалить русификатор, если этого ещё не было сделано по инструкции из секции «[Инструкция по удалению перевода](#инструкция-по-удалению-перевода)»;
- Скачать архив «[Wanderstop_OriginalFiles_csv.zip](https://github.com/Dontaz/Wanderstop-RU/releases/download/1.07-20260612/Wanderstop_OriginalFiles_csv.zip)»;
- Открыть архив «Wanderstop_OriginalFiles_csv.zip»;
- Перенести все файлы (20 штук) в формате «.csv» в папку «Dialogue» по пути «\Wanderstop\TheClearing\Content\Data\»;
- Готово, можно запускать игру.

## Пример перевода

![ex1](img/wanderstop_example_1.png)

![ex2](img/wanderstop_example_2.png)

## Прогресс перевода

```mermaid
pie showData
    title Персонаж «Ren» (редактура)
    "Готово" : 316
    "Осталось" : 441
	"Переведено" : 757
```

## Дисклеймер

Данный перевод является неофициальным и фанатским. Он создан исключительно в ознакомительных целях и распространяется бесплатно. Я не преследую коммерческих целей. Все права на игру принадлежат её компании-разработчику и издателю. Если вам понравилась игра, пожалуйста, поддержите разработчиков покупкой лицензионной копии. 

Установка, использование или модификация файлов осуществляется пользователем добровольно, по собственной инициативе и под его личную ответственность. Автор перевода не несёт ответственности за возможные последствия, в том числе технические неполадки, некорректную работу программы или утрату данных. Используя данный материал, вы подтверждаете, что принимаете на себя все риски.
