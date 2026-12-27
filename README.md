### Домашнее задание по лекции "Ветвления в Git" - Яковлев Кирилл

## 1. Подготовка репозитория
В ветке `main` создан каталог `branching` с файлами `merge.sh` и `rebase.sh`, сделан базовый коммит `1686b2b` (`prepare for merge and rebase`) и отправлен в удалённый репозиторий.

## 2. Работа с веткой `git-merge`
* Создана ветка `git-merge` от коммита `1686b2b`.
* В файле `branching/merge.sh` выполнена замена `$*` на `$@` — коммит `449a030` (`merge: @ instead *`).
* Скрипт `branching/merge.sh` переписан с использованием цикла `while` и команды `shift` — коммит `cbf2a05` (`merge: use shift`).

## 3. Изменения в ветке `main`
* Выполнен возврат в ветку `main`.
* Обновлён файл `branching/rebase.sh` (переход на `"$@"` и добавлен разделитель `echo "====="`) — коммит `f02a26d` (`main: update rebase.sh`).

## 4. Работа с веткой `git-rebase`
* От базового коммита `1686b2b` создана ветка `git-rebase`.
* В файл `branching/rebase.sh` внесено изменение с выводом `echo "Parameter: $param"` — коммит `git-rebase 1`.
* Вывод изменён на `echo "Next parameter: $param"` — коммит `git-rebase 2`.

## 5. Слияние `git-merge` и интерактивный `rebase` ветки `git-rebase`
* Ветка `git-merge` слита в `main` без конфликтов — коммит `52312d9` (`Merge branch 'git-merge'`).
* Для ветки `git-rebase` выполнен `git rebase -i main` с объединением двух коммитов через `fixup`.
* В ходе `rebase` последовательно разрешены два конфликта в `branching/rebase.sh`: на первом шаге оставлен вариант из `main`, на втором — `echo "Next parameter: $param"`.
* Обновлённая ветка `git-rebase` отправлена в удалённый репозиторий с флагом `-f` (`git push -u origin git-rebase -f`).
* Ветка `git-rebase` слита в `main` перемоткой (`Fast-forward`) без конфликтов — финальный коммит `064e706` (`git-rebase 1`).

## 6. Итоговое содержимое скриптов

### `branching/merge.sh`
```bash
#!/bin/bash
# display command line options

count=1
while [[ -n "$1" ]]; do
    echo "Parameter #$count = $1"
    count=$(( $count + 1 ))
    shift
done
```

### `branching/rebase.sh`
```bash
#!/bin/bash
# display command line options

count=1
for param in "$@"; do
    echo "Next parameter: $param"
    count=$(( $count + 1 ))
done

echo "====="
```

## 7. Итоговый граф коммитов

Вывод команды `git log --oneline --graph --all`:

```text
* 064e706 (HEAD -> main, origin/main, origin/git-rebase, origin/HEAD, git-rebase) git-rebase 1
*   52312d9 Merge branch 'git-merge'
|\
| * cbf2a05 (origin/git-merge, git-merge) merge: use shift
| * 449a030 merge: @ instead *
* | f02a26d main: update rebase.sh
|/
* 1686b2b prepare for merge and rebase
```

Ссылка на граф сети в GitHub: https://github.com/djimboliv/devops-netology/network
