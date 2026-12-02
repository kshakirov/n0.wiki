# Performance

[English](https://github.com/kshakirov/n0/wiki/Performance) · [Главная](https://github.com/kshakirov/n0/wiki/Home-RU)

Источник результатов и команд воспроизведения — [bench/post-chunked/README.md](https://github.com/kshakirov/n0/blob/dev-optimized/bench/post-chunked/README.md). Таблицы здесь намеренно не дублируются.

Измеряется весь текущий серверный путь, не только Rust. Различаем fixed/chunked, фиксируем ревизию и незакоммиченные изменения, отделяем CPU/аллокационное профилирование от RPS. Одиночные запуски в разные дни — предварительные наблюдения, не контролируемая оценка ускорения.
