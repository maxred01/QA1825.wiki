Подготовка структуры проекта

Создайте следующую структуру папок в вашем проекте:

```
your_project/
├── src/
│   └── your_package_name/       # Замените на имя вашего пакета
│       ├── __init__.py
│       ├── page/                # Папка с Page Objects
│       │   ├── __init__.py
│       │   └── ...              # Ваши файлы страниц
│       └── conftest.py          # Файл с фикстурами Pytest
├── tests/                       # Ваши тесты (не будут включены в пакет)
├── setup.py
└── README.md
```

Настройка setup.py

Создайте/обновите файл setup.py в корне проекта:

```python
from setuptools import setup, find_packages

setup(
    name="your-package-name",  # Замените на имя вашего пакета
    version="0.1.0",           # Укажите версию вашего пакета
    package_dir={"": "src"},
    packages=find_packages(where="src"),
    include_package_data=True,
    install_requires=[
        "selenium>=4.0",
        "pytest>=7.0"
        # Добавьте другие зависимости
    ],
    description="Описание вашего фреймворка",
    long_description=open("README.md").read(),
    long_description_content_type="text/markdown",
    # Дополнительные метаданные (опционально)
    author="Ваше имя или команды",
    author_email="your.email@example.com",
    url="https://github.com/your-username/your-repo",
    classifiers=[
        "Programming Language :: Python :: 3",
        "License :: OSI Approved :: MIT License",
        "Operating System :: OS Independent",
    ],
    python_requires='>=3.6',
)
```

Добавление необходимых файлов

1. Убедитесь, что в папке src/your_package_name/ есть файл __init__.py
2. В папке src/your_package_name/page/ создайте файл __init__.py (может быть пустым)
3. Разместите файл conftest.py в папке src/your_package_name/

Сборка пакета

Установите необходимые инструменты и соберите пакет:

```bash
# Установите setuptools и wheel
pip install setuptools wheel

# Соберите пакет
python setup.py sdist bdist_wheel
```

После выполнения этих команд в вашем проекте появится папка dist/ с собранными пакетами.

Регистрация в TestPyPI

1. Создайте аккаунт на TestPyPI
2. Подтвердите email (обязательно для первой публикации)

Загрузка пакета в TestPyPI

Установите twine и загрузите пакет:

```bash
# Установите twine
pip install twine

# Загрузите пакет в TestPyPI
twine upload --repository-url https://test.pypi.org/legacy/ dist/*
```

Вам будет предложено ввести имя пользователя и пароль от вашего аккаунта TestPyPI.

Проверка установки

Протестируйте установку вашего пакета из TestPyPI:

```bash
pip install --index-url https://test.pypi.org/simple/ your-package-name
```
