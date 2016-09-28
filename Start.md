Генерируем новый ключ

    ssh-keygen -t rsa -b 4096 -C "User@mail.com"

Добавляем публичный ключ на сайте https://github.com/settings/keys

Тест соединения

    ssh -T git@github.com

Меняем http ссылку на ssh

    git remote set-url origin git@github.com:kmaximv/Wi-Fi-Sensor.git