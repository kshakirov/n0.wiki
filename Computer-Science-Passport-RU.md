# Computer Science Passport

[English](https://github.com/kshakirov/n0/wiki/Computer-Science-Passport) · [Главная](https://github.com/kshakirov/n0/wiki/Home-RU)

| Компонент | Вычислительная модель | Реализация |
|---|---|---|
| Request/header parser | Конечное управление с регистрами | Подмножество реализовано; заголовки повторно разбираются из накопленного входа |
| Body parser | Потоковый автомат с блочными переходами данных | Fixed и chunked |
| URI Router | Остаточные языки, адресное переписывание, фильтрация альтернатив | Экспериментальный компилятор и незавершённый декодер |
| Network runtime | Событийное исполнение | Цикл Node.js, синхронные N-API-вызовы |

[Модель nuXmv](https://github.com/kshakirov/n0/blob/dev-optimized/nuxmv/body_parse_automaton_ver_5.smv) ограничена диапазонами и предполагает допустимость счётчиков и места в арене. Она не доказывает корректность всего Rust-кода. Инвариант остаточного языка маршрутизатора пока исследовательская цель.
