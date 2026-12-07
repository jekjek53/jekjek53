<div align="center">
  <h1>Евгений Чернявский</h1>
  <p><b>Независимый разработчик · настольные ИИ-инструменты для Windows · Python, локальный подход</b></p>
  <p>Делаю локальные ИИ-инструменты, которые решают реальные задачи, — данные остаются на вашем компьютере.</p>
</div>

---

### О себе

Разрабатываю настольные приложения от начала до конца: от захвата звука и распознавания речи
до уровня LLM и интерфейса. Для меня важны три вещи: **приложение должно работать на реальном компьютере**,
**данные пользователя должны оставаться локально**, а пользовательский интерфейс должен быть понятен
нетехническому пользователю.

Опыт в мобильной разработке (Kotlin/Java) и backend/desktop Python. Полный цикл: WASAPI, VAD,
гибридное распознавание речи (облако + локальный резерв), промптинг LLM, FastAPI, веб-фронтенды,
внутренности Windows.

### Основной проект

| Проект | Что это |
|---|---|
| **[PrepSay](https://prepsay.ru)** | Подготовка к собеседованиям на русском языке: резюме под конкретную вакансию строго из фактов кандидата, голосовой тренажёр с разбором каждого ответа (ситуация — задача — действия — результат) и итоговое досье. Python, FastAPI, WASAPI, облачные LLM/STT + локальный резерв. Сайт: [prepsay.ru](https://prepsay.ru), Telegram-бот: [@prepsay_bot](https://t.me/prepsay_bot). |

### Открытый код

- **[CallRecorder manual — A51](https://github.com/jekjek53/callrecorder-manual-a51)** — ручная запись звонков для Samsung A51 / Android 13 без рута: оверлей-кнопка, авто-стоп по IDLE, M4A/AAC 16 кГц под облачную расшифровку. Kotlin, Foreground Service, инженерные заметки без воды.

### Стек

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Windows](https://img.shields.io/badge/Windows-WASAPI%20%2B%20Win32-0078D6?logo=windows&logoColor=white)
![LLM/STT](https://img.shields.io/badge/LLM%20%2B%20STT-local--first-111827)

### Принципы

- **Локальный подход** — речь, расшифровки и документы живут на диске пользователя, а не в чужом облаке.
- **Честная невидимость** — если приложение обещает не попадать в демонстрацию экрана, оно это проверяет (WDA_EXCLUDEFROMCAPTURE с подтверждением).

---

<div align="center">
  <sub>Открыт к фриланс-проектам и сотрудничеству — контакты в профиле.</sub>
</div>
