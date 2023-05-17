Welcome to the stocks_patterns wiki!

Данный проект является учебным и реализуется в рамках соревнования на платформе ods.ai (ссылка на соревнование https://ods.ai/tracks/ml-in-production-spring-23).

Техническое задание вы можете посмотреть по ссылке [Техническое задание](https://github.com/fasthydra/stocks_patterns/wiki/%D0%A2%D0%B5%D1%85%D0%BD%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%BE%D0%B5_%D0%B7%D0%B0%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5).

Авторы:
[Алексей](https://github.com/fasthydra),
[Николай](https://github.com/Nikc-mk)

Проверка линтерами локально [black, isort, flake8, mypy](https://github.com/fasthydra/stocks_patterns/blob/master/.pre-commit-config.yaml)

Проверка линтерами на github при push и pull_request [black, isort, flake8, mypy](https://github.com/fasthydra/stocks_patterns/blob/master/.github/workflows/pre-commit.yaml)

Проверка [Black](https://github.com/fasthydra/stocks_patterns/blob/master/.github/workflows/black_check.yaml) на github при push и pull_request

Проверка [Flake8](https://github.com/fasthydra/stocks_patterns/blob/master/.github/workflows/flake8_check.yaml) на github при push и pull_request в ветку master

Настроить [DVC для хранения данных в S3](https://github.com/fasthydra/stocks_patterns/blob/master/dvc.yaml) и для запуска пайплайна

Сохранить зависимости проекта в соответствующем вашему [менеджеру зависимостей](https://github.com/fasthydra/stocks_patterns/blob/master/pyproject.toml) формате

[CLI](https://github.com/fasthydra/stocks_patterns/blob/master/src/data/load_data_from_moex.py) вызывается командой load_data или poetry run load_data.  
Все модули, которые могут вызывать из командной строки, размещаются строго в каталоге [/workflows](https://github.com/fasthydra/stocks_patterns/tree/master/workflows).


