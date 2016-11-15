`git stash` Спрятать изменения не вошедшие в коммит

`git stash list` Посмотреть заначки

`git stash apply` Применить заначку

`git stash apply stash@{2}` Применить третью заначку

`git stash drop stash@{0}` Удалить заначку

`git stash pop` применить спрятанные изменения и сразу же удалить их из стека

`git stash show -p stash@{0} | git apply -R` Откат применения спрятанных изменений

`git stash branch testchanges` Создание ветки из спрятанных изменений