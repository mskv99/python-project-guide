# Для чего эта документация?

Эта документация — практическое руководство по разработке и сопровождению Python-проектов. Она предназначено для самостоятельного изучения и для студентов: здесь собраны инструменты, соглашения и рабочие процессы, которые помогают создавать понятные, воспроизводимые и удобные для совместной работы проекты.

Материалы оформляются в виде документации MkDocs и дополняются по мере разбора новых тем. Для каждого инструмента рассматриваются его назначение, базовая настройка и применение в типичном проекте.

Ссылка на сайт с документацией инструмента: [mkdocs.org](https://www.mkdocs.org).

## Команды

* `mkdocs new [dir-name]` - Create a new project.
* `mkdocs serve` - Start the live-reloading docs server.
* `mkdocs build` - Build the documentation site.
* `mkdocs -h` - Print help message and exit.

## Структура для создания документации

    mkdocs.yml    # The configuration file.
    docs/
        index.md  # The documentation homepage.
        ...       # Other markdown pages, images and other files.

# Содержание
- `Virtual Environments and Dependencies` - управление виртуальными окружениями и зависимостями проекта с `uv`, `conda`, `pip`
- `Packaging` - создание пакета из проекта
- `Jupyter` - работа с ноутбуками 
- `Code Style` - cтиль кода, форматирование и соглашения о названиях
- `Command Line Interface (CLI)` - Командная строка и конфигурация приложений
- `Hydra` - работа с конфигами
- `Git` - ветки, коммиты, Pull Request и командная разработка
- `Testing`
- `Logging`
- `CI/CD`
- `Docker`
