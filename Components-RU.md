# Components

[English](https://github.com/kshakirov/n0/wiki/Components) · [Главная](https://github.com/kshakirov/n0/wiki/Home-RU)

## Node.js Network Layer

Событийная TCP-обвязка; вход: data сокета; выход: эхо тела. Состояние: массивы на соединение и накопленный заголовок. Память: буферы Node. Алгоритм: накопить заголовок, вызвать addon, выдать заполненную порцию. Инвариант: состояние тела относится к одному соединению. Ограничения: один запрос, нет лимита накопления заголовков и полной политики ошибок.

[Код](https://github.com/kshakirov/n0/blob/dev-optimized/src/node/main.js) · [Реестр ADR](https://github.com/kshakirov/n0/wiki/Engineering-Decisions-RU)

## N-API Boundary

Типизированная синхронная граница; вход: два Buffer и три Int32Array; выход: изменения памяти либо JS-ошибка преобразования. Состояние: восстановленный BodyParserState. Память: заимствованные срезы на вызов. Алгоритм: преобразовать коды enum, вызвать ядро, сохранить поля. Инвариант: коды соответствуют enum. Ограничения: ручное соответствие; не все предусловия парсера проверяются.

[Код](https://github.com/kshakirov/n0/blob/dev-optimized/src/rust/addon/src/lib.rs) · [Реестр ADR](https://github.com/kshakirov/n0/wiki/Engineering-Decisions-RU)

## Rust Core

Чистая библиотека; вход/выход: функции парсинга и типы состояний. Модель: композиция байтовых обработчиков. Память и состояние даёт вызывающий код. Алгоритм разделён на header, body, request, router. Инвариант: ядру не нужна Node. Ограничения: экспериментальный интерфейс, не стабильный публичный ABI.

[Код](https://github.com/kshakirov/n0/blob/dev-optimized/src/rust/n0-core/src/lib.rs) · [Реестр ADR](https://github.com/kshakirov/n0/wiki/Engineering-Decisions-RU)

## HTTP Request Automaton

Конечное управление с регистрами; вход: байты, таблица заголовков, фаза и состояние тела; выход: изменённая фаза, результат и тело. Состояние: Header/Body/Finished и локальное распознавание заголовков. Алгоритм: заголовки, выбор режима, остаток того же буфера. Инвариант: значения обычных следующих заголовков не перезаписывают тип тела. Ограничения: неполная проверка синтаксиса, регистра и пробелов; конфликт framing-заголовков не разрешён. Таблица результата: [метод, тип тела, Content-Length].

[Код](https://github.com/kshakirov/n0/blob/dev-optimized/src/rust/n0-core/src/request.rs) · [Реестр ADR](https://github.com/kshakirov/n0/wiki/Engineering-Decisions-RU)

## HTTP Body Automaton

Потоковый автомат с регистрами; вход: байты, смещение и BodyParserState; выход: тело в арене, arena_ptr, статус и остаток. Состояние включает delimiter_context. Память: свежая заимствованная арена. Алгоритм: блочное копирование данных известной длины, пошаговая разметка. Инварианты: разметка не попадает в тело, остаток считает данные, Success останавливает чтение. Ограничения: не полностью обработаны заполнение арены, переполнения, ошибочный ввод и повторное терминальное состояние; нет extensions и trailers.

[Код](https://github.com/kshakirov/n0/blob/dev-optimized/src/rust/n0-core/src/body.rs) · [Реестр ADR](https://github.com/kshakirov/n0/wiki/Engineering-Decisions-RU)

## URI Router

Экспериментальный маршрутизатор остаточных языков. Вход: векторы шаблонов, затем путь; выход компилятора: байтовые векторы. Формат: двухбайтовое big-endian смещение суффикса, байт числа параметров, литералы/резервы по 128 байтов, далее пары [длина имени, имя]. Декодер изменяет рабочие копии, перезаписывает маркеры и вырезает резерв на '/'; кандидаты удаляются с конца. Целевой инвариант: сохранять ровно совместимые с префиксом маршруты. Ограничения: декодер пока не возвращает альтернативы; полное совпадение, RouteID, смещения суффикса после drain, конечные параметры и границы не доведены.

[Код](https://github.com/kshakirov/n0/blob/dev-optimized/src/rust/n0-core/src/router.rs) · [Реестр ADR](https://github.com/kshakirov/n0/wiki/Engineering-Decisions-RU)
