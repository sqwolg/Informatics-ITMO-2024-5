# Лабораторная работа №5

## Инструменты
Git, Bash, Git Hooks, Git Flow

### Задание 1 - Автоматизация проверки формата файлов при коммите

#### Ход работы

**1. Создание скрипта проверки .txt файлов**

**Файл: `.git/hooks/pre-commit`**
```bash
#!/bin/bash

echo "=== Запуск проверки .txt файлов перед коммитом ==="

# Получаем список файлов, которые готовы к коммиту
FILES_TO_COMMIT=$(git diff --cached --name-only --diff-filter=ACM)

HAS_ERRORS=0

for FILE in $FILES_TO_COMMIT; do
    if [[ "$FILE" == *.txt ]]; then
        echo "Проверка файла: $FILE"
        
        if [ ! -f "$FILE" ]; then
            echo "[ERROR]: Файл $FILE не существует"
            HAS_ERRORS=1
            continue
        fi
        
        if [ ! -s "$FILE" ]; then
            echo "[ERROR]: Файл $FILE пустой"
            HAS_ERRORS=1
            continue
        fi
        
        if ! tail -n 3 "$FILE" | grep -q "Author:"; then
            echo "[ERROR]: В файле $FILE отсутствует подпись автора (Author:)"
            echo "   Добавьте подпись в формате: Author: Ваше Имя"
            HAS_ERRORS=1
        else
            echo "✅ Файл $FILE прошел проверку"
        fi
    fi
done

if [ $HAS_ERRORS -ne 0 ]; then
    echo ""
    echo "[ERROR]: Коммит отклонен. Исправьте ошибки и попробуйте снова."
    exit 1
else
    echo ""
    echo "✅ Все проверки пройдены успешно. Коммит может быть выполнен."
    exit 0
fi
```

**2. Делаем скрипт исполняемым**
```bash
chmod +x .git/hooks/pre-commit
```

**3. Пример файла .txt, который не проходит проверку**

Файл: `example.txt`
```
Hello!
I am the last lab!
It's test file.
```

Попытка сделать коммит:
```
git add example.txt

git commit -m "Add example.txt"
=== Запуск проверки .txt файлов перед коммитом ===
Проверка файла: example.txt
[ERROR]: В файле example.txt отсутствует подпись автора (Author:)
   Добавьте подпись в формате: Author: Ваше Имя

[ERROR]: Коммит отклонен. Исправьте ошибки и попробуйте снова.
```

**4. Пример файла .txt, который проходит проверку**

Файл: `example_succes.txt`
```
Hello!
It's test file.

Author: Last Lab
```
Попытка сделать коммит:
```
git add example_succes.txt

git commit -m "Add example_succes.txt"
=== Запуск проверки .txt файлов перед коммитом ===
Проверка файла: example_succes.txt
✅ Файл example_succes.txt прошел проверку

✅ Все проверки пройдены успешно. Коммит может быть выполнен.
[master (корневой коммит) dc233ac] Add example_succes.txt
 1 file changed, 4 insertions(+)
 create mode 100644 example_succes.txt
```


## Задание 2 - Использование Git Flow в проекте

**1. Установка Git Flow**
```bash
brew install git-flow
```

**2. Инициализация Git Flow в репозитории**
```bash
git flow init
```
Ответы на вопросы инициализации:
```
Which branch should be used for bringing forth production releases?
   - master
Branch name for production releases: [master] 
Branch name for "next release" development: [develop] 
How to name your supporting branch prefixes?
Feature branches? [feature/] 
Release branches? [release/] 
Hotfix branches? [hotfix/] 
Support branches? [support/] 
Version tag prefix? [] 
```

**3. Создание и разработка новой функциональности**
```bash
# Создаем ветку для новой функциональности
git flow feature start task-management

# Создаем файл с функционалом создания задачи
cat > task_manager.py << 'EOF'
def create_task(title, description):
    # Логика создания задачи
    print(f"Создана новая задача: {title}")
EOF

# Добавляем и коммитим изменения
git add task_manager.py
git commit -m "Добавление функционала создания задачи"

# Добавляем еще функционал
cat >> task_manager.py << 'EOF'

def list_tasks():
    # Логика получения списка задач
    print("Список всех задач")
EOF

git add task_manager.py
git commit -m "Добавлена функция получения списка задач"
```

**4. Завершение функциональности**
```bash
# Завершаем разработку функциональности
git flow feature finish task-management
```

**Результат:**
- Автоматическое переключение на ветку develop
- Автоматическое слияние feature/task-management в develop
- Удаление ветки feature/task-management

**5. Создание и работа с релизом**

```bash
# Создаем релиз
git flow release start v1.0.0

# Обновляем версию
echo "v1.0.0" > version.txt
git add version.txt
git commit -m "Обновлена версия для релиза v1.0.0"

# Завершаем релиз
git flow release finish v1.0.0
```

**Результат:**
- Автоматическое слияние в master и develop
- Создание тега v1.0.0
- Удаление ветки release/v1.0.0

**6. Создание и работа с hotfix**
```bash
# Создаем hotfix для критической ошибки
git flow hotfix start hotfix-1.0.1

# Исправляем ошибку
cat > file_with_error.py << 'EOF'
def fixed_function():
    # Исправленная логика
    print("Исправленная функция работает корректно")
EOF

git add file_with_error.py
git commit -m "Исправлена критическая ошибка в функции"

# Завершаем hotfix
git flow hotfix finish hotfix-1.0.1
```

**Результат:**
- Автоматическое слияние в master и develop
- Создание тега hotfix-1.0.1
- Удаление ветки hotfix/hotfix-1.0.1

**7. Отправка изменений на удаленный репозиторий**
```bash
# Отправляем все ветки и теги
git push origin develop
git push origin master
git push --tags
```

*Результат:*

- *Задание 1: Работа с Git Hooks. Cоздание скрипта, который проверяет каждый коммит по определённому правилу, в нашем случае проверка на существование файла, пустоту и подпись автора в конце файла.*
- *Задание 2: Работа с Git Flow. Практические навыки: cоздание и завершение feature веток, работа с release ветками, создание и применение hotfix, автоматическое слияние между ветками, работа с тегами версий.*
