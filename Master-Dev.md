### Сделать ветку dev копией ветки master

***

Переключаемся на ветку **dev**

`git checkout dev`

Сбрасываем ветку **dev** на состояние ветки **master**

`git reset --hard master`

Принудительно обновляем удаленную ветку **dev**

`git push -f origin dev`

