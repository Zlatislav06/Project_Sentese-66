# 🃏 Santase (66) Card Game (C++)

Конзолна реализация на популярната българска игра с карти „Сантасе“ (66), написана изцяло на C++. Проектът е разработен с фокус върху чистата геймплей логика, управлението на състоянията (Game States) и алгоритмичното раздаване и оценяване на карти.

## 🚀 Ключови функционалности
* **Пълна геймплей логика:** Имплементирани са всички официални правила на играта – раздаване, цепене, обявяване на 20 и 40, затваряне на талона (триене на точки) и смяна на коза.
* **AI Противник (Бот):** Интелигентна система за вземане на решения от страна на компютъра, базирана на текущите карти в ръката и оставащите точки до 66.
* **Управление на тестето:** Алгоритъм за разбъркване (shuffling) на тестето и прецизно следене на оставащите карти.

## 🛠️ Използвани технологии и концепции
* **Език на програмиране:** C++ (ISO C++17 / C++20)
* **ООП Структура:** Разделение на логиката чрез класове като `Card`, `Deck`, `Player`, `Bot` и `GameEngine`.
* **Алгоритми и структури:** Използване на `std::vector` за ръцете на играчите и `std::stack` / `std::queue` за управление на тестето с карти.
* **Предотвратяване на уязвимости:** Защита от неоторизиран достъп до паметта и липса на memory leaks при динамично създаване на игрови сесии.

## 💻 Как изглежда играта (Скрийншоти)

Начално меню:
<img width="1357" height="192" alt="image" src="https://github.com/user-attachments/assets/3907e2be-3c4b-49d5-8c48-a565e87ace6d" />

Главно меню:
<img width="1358" height="147" alt="image" src="https://github.com/user-attachments/assets/0be99975-7d81-4ea6-b9d2-26cf64969be2" />

Цепене на дека:
<img width="1352" height="113" alt="image" src="https://github.com/user-attachments/assets/f054c9ba-dcfc-49f1-ae98-f52998e5a5a8" />

Преход на самата игра:
<img width="1355" height="407" alt="image" src="https://github.com/user-attachments/assets/442d0460-beed-4a47-a141-27d18bdbcaee" />
<img width="630" height="285" alt="image" src="https://github.com/user-attachments/assets/895812ee-e860-4170-bd08-98f4641352ac" />
<img width="733" height="553" alt="image" src="https://github.com/user-attachments/assets/6fd0a59e-ffd9-4f50-9533-4c6fdb012a34" />
<img width="968" height="606" alt="image" src="https://github.com/user-attachments/assets/39a77291-7dae-4382-8c0a-a35e39de1eb9" />
<img width="747" height="237" alt="image" src="https://github.com/user-attachments/assets/f4bc6963-9647-457f-a430-1190297e52f6" />
<img width="536" height="122" alt="image" src="https://github.com/user-attachments/assets/79772840-2e55-4f45-a1a2-eecdfbd1a819" />







## ⚙️ Как се стартира
1. Клонирайте репозиторито.
2. Отворете проекта във Visual Studio или го компилирайте през терминал:
   ```bash
   g++ main.cpp -o SantaseGame
   ./SantaseGame
   ```
