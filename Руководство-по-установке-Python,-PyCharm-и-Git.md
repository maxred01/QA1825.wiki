# Руководство по установке Python, PyCharm и Git

## Содержание
1. [Установка ПО](#установка-по)
   - [Windows](#windows)
   - [macOS](#macos)
   - [Linux](#linux)
2. [Интеграция с GitHub](#интеграция-с-github)
   - [Авторизация в PyCharm](#авторизация-в-pycharm)
   - [Клонирование репозитория](#клонирование-репозитория)

---

## Установка ПО <a name="установка-по"></a>

### Windows <a name="windows"></a>

#### 1. Установка Python
1. Скачайте установщик с [официального сайта](https://www.python.org/downloads/windows/)
2. Запустите файл `.exe`
3. **Обязательно** отметьте галочку `Add Python to PATH`
4. Нажмите `Install Now`

![Python Windows Install](https://example.com/path-to-screenshot.png) *Заметьте: замените ссылку на реальный скриншот*

#### 2. Установка Git
```bash
# Для проверки установки после завершения:
git --version
```

#### 3. Установка PyCharm
- Скачайте [Community Edition](https://www.jetbrains.com/pycharm/download/#section=windows)
- Следуйте шагам мастера установки

---

### macOS <a name="macos"></a>

#### 1. Установка Python
```zsh
# Проверка текущей версии:
python3 --version

# Если не установлен:
brew install python
```

#### 2. Установка Git
```zsh
# Обновление существующей версии:
brew install git
```

---

### Linux (Ubuntu/Debian) <a name="linux"></a>

#### 1. Установка Python
```bash
sudo apt update && sudo apt install python3
```

#### 2. Установка Git
```bash
sudo apt install git
```

---

## Интеграция с GitHub <a name="интеграция-с-github"></a>

### Авторизация в PyCharm <a name="авторизация-в-pycharm"></a>
1. `File` → `Settings` → `Version Control` → `GitHub`
2. Нажмите `+` → `Log In via GitHub`
3. Разрешите доступ через браузер

**Если требуется токен:**
1. Перейдите: `GitHub → Settings → Developer Settings → Personal Access Tokens`
2. Создайте токен с правами: `repo`, `admin:org`, `workflow`

---

### Клонирование репозитория <a name="клонирование-репозитория"></a>
1. В PyCharm: `Get from VCS` (главный экран)
2. Вставьте URL репозитория:
   ```text
   https://github.com/ваш-логин/ваш-репозиторий.git
   ```
3. Выберите папку назначения
4. Нажмите `Clone`

![Clone Repository](https://example.com/path-to-clone-screenshot.png)

---

## Частые проблемы
❌ **Python не найден в системе**:
- Перезагрузите компьютер после установки
- Проверьте переменную PATH

❌ **Ошибка авторизации GitHub**:
- Убедитесь, что токен имеет правильные права
- Проверьте подключение к интернету