<div align="center">
  <img src="./assets/owl.png" width="108" alt="Сова Badik">
  <h1>Badik Audio Control</h1>
  <p>Системный эквалайзер для Windows<br>Настрой звук музыки, игр и браузера в одном окне.</p>
  <p><a href="https://github.com/deadfrees/Badik-Releases/releases/latest/download/Badik-Audio-Control-Setup.exe"><img src="./assets/download.svg" width="342" alt="Скачать Badik Audio Control для Windows x64"></a></p>
  <p><b>1.0.0 Stable</b> · Windows 10 и 11 · 3,34 МБ · RU / EN</p>
  <p><a href="https://github.com/deadfrees/Badik-Releases/releases/latest">Страница релиза</a>　·　<a href="https://github.com/deadfrees/Badik-Releases/releases/latest/download/Badik-Audio-Control-Setup.exe.sha256">SHA-256</a></p>
</div>

---

### Первый запуск

1. [Скачай установщик](https://github.com/deadfrees/Badik-Releases/releases/latest/download/Badik-Audio-Control-Setup.exe) и установи Badik Audio Control. Для интерфейса нужен Microsoft Edge WebView2 Runtime.
2. Открой **Устройства → Мастер настройки**. Проверь, что мастер нашёл нужные наушники или динамики.
3. Для обработки звука нужен [Equalizer APO](https://sourceforge.net/projects/equalizerapo/). Он устанавливается отдельно. Если мастер не обнаружил привязку, выбери нужный выход в **Device Selector → Playback devices** и следуй подсказкам установщика.
4. Вернись в мастер и повтори проверку. Выбери профиль, например **No Bass**, если хочется уменьшить бас, и примени его.

> Установщик 1.0.0 без цифровой подписи. Windows может показать предупреждение. Для проверки файла сравни результат команды ниже с SHA-256 на странице релиза.

<details>
<summary>Как проверить загрузку в PowerShell</summary>

Открой PowerShell в папке с установщиком и выполни команду

~~~powershell
Get-FileHash .\Badik-Audio-Control-Setup.exe -Algorithm SHA256
~~~

Если значения отличаются, не запускай файл.

</details>

### Настрой звук под себя

| Раздел | Возможности |
| :--- | :--- |
| **Эквалайзер** | 10, 15 или 31 полоса, параметрические фильтры и защита от клиппинга |
| **Профили** | 16 готовых вариантов, сохранение своих настроек и автопереключение при смене выхода |
| **Приложения** | Громкость и отключение звука для отдельных приложений |
| **Спектр** | Визуализация частот на выбранном выходе по запросу |

При входе в Windows приложение по умолчанию запускается в трее. Автозапуск можно отключить в настройках.

Обработка рассчитана на совместимые стереовыходы с Equalizer APO. Устройства BEHRINGER и UM2 в этой версии исключены из управления.
