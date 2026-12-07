<div align="center">
  <h1>Евгений Чернявский</h1>
  <p><b>Долгосрочная память для LLM-компаньонов · архитектура персонажей · продукты на её основе</b></p>
  <p lang="en"><i>I build long-term memory for LLM companions and products on top of it — the layer that stays weak in raw models: drift, confabulation, cost. Deterministic engines over probabilistic generators.</i></p>
</div>

---

### Проекты

| Проект | Что это |
|---|---|
| **[PrepSay](https://prepsay.ru)** — [prepsay.ru](https://prepsay.ru) | Подготовка к собеседованиям для соискателей 45+: голосовой тренажёр с разбором каждого ответа, резюме строго из фактов кандидата, веб-версия без установки, пакеты без подписки («код = аккаунт»). Python/FastAPI + шлюз на VPS. Telegram: [@prepsay_bot](https://t.me/prepsay_bot) |
| **[Your Girlfriends](https://perchance.org/my-girlfriend-en)** | AI-компаньон с характером, сном, расписанием и многослойной памятью: ~1 700 посетителей в день, 45,6% возвратов, ~285 тыс. сообщений за первый месяц, 571 установка PWA. EN/DE, живой продукт |
| **MDMP → State-Driven Persona Anchoring** | Авторская методология: реконструкция коммуникативного профиля человека (решения в точках неопределённости, а не лексика) и архитектура «модель отчитывается — движок гарантирует»: канал `<state>`, карточка персоны как единый источник правды. Статья — в подготовке |

### Теоретическая основа памяти

Память в проектах построена по компараторной гипотезе гиппокампа **О. С. Виноградовой** («Гиппокамп и память», 1975; *Hippocampus as Comparator System*, 2001): новое и значимое — кодируется, знакомое — игнорируется. Слои угасают с разными скоростями: дословный хвост → сжатая сводка → досье фактов → текущее отношение. Поверх — детерминированный канал состояния и асимметричная эмоциональная физика (доверие +2 вверх / −6 вниз).

### Стек

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)

Классические JS-модули в жёстком порядке подключения (Perchance/APK), Python/FastAPI + SQLite на сервере, промпт-инжиниринг персонажей, PWA и APK-дистрибуция. Открытый код: **[CallRecorder manual — A51](https://github.com/jekjek53/callrecorder-manual-a51)** — запись звонков на Samsung A51 без рута (Kotlin, Foreground Service).

### Принципы

- **Детерминизм поверх вероятности.** LLM только отчитывается о состоянии — гарантии даёт движок.
- **Персонаж, а не фильтр.** Границы — часть характера и вынесены в настройки пользователя, не в цензуру.
- **Приватность.** Переписки живут на устройстве пользователя; сервер видит только агрегированные счётчики.

---

<div align="center">
  <sub>Открыт к консалтингу по памяти LLM и архитектуре AI-компаньонов. Контакт: <b>jekjek53@gmail.com</b></sub>
</div>
