# JMeter REST API Homework

## Опис
Для тестування було використано локальний REST API (qa_pro_rest_app),
запущений у Docker за адресою http://localhost:3001/characters.

## Налаштування тест-плану
У JMeter створено всі доступні API-запити:
- GET /characters
- POST /character
- PUT /character/{id}
- DELETE /character/{id}

baseUrl винесено у змінну (User Defined Variables).
У POST-запиті використано рандомну генерацію імені.

Додано listeners:
- Aggregate Report
- Graph Results
## Логіка для PUT/DELETE
Після POST-запиту використано JSON Extractor для збереження id створеного персонажа у змінну charId.
Далі використано If Controller з перевіркою, що charId > 0, і всередині виконуються:
- PUT /character/{id}
- DELETE /character/{id}

Таким чином кожен потік працює зі своїм id і PUT/DELETE виконуються стабільно.

## Block 1 (без Duration Assertion)
HTML-репорти:
- 100 users, ramp-up 1, loop 1 → reports/block1_report_100
- 1000 users, ramp-up 1, loop 2 → reports/block1_report_1000
- 3000 users, ramp-up 1, loop 4 → reports/block1_report_3000

Кількість користувачів у третьому запуску була зменшена порівняно з вимогами через обмеження локального середовища.

## Block 2 (з Duration Assertion)
До всіх запитів додано Duration Assertion з порогом 5000 ms.

HTML-репорти:
- 1000 users, ramp-up 2, loop ∞, duration 30s → reports/block2_report_1000_30s
- 1000 users, ramp-up 3, loop ∞, duration 60s → reports/block2_report_1000_60s
- 1000 users, ramp-up 5, loop ∞, duration 180s → reports/block2_report_1000_180s

При збільшенні кількості користувачів понад 1000
у локальному середовищі з’являлися помилки Connection refused / Connection reset,
тому використано максимально стабільне навантаження.
