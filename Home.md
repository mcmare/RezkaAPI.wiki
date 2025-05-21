## Установка

копируем репозиторий

```bash
git clone https://github.com/mcmare/RezkaAPI.git
```
заходим в каталог
```bash
cd RezkaAPI
```
создаем файл .env, где login логин от сайта, а password пароль
```bash
touch .env && echo -e "REZKA_LOGIN=login\nREZKA_PASSWORD=password\n"
```
устанавливаем окружение
```bash
python3 -m venv venv
```
устанавливаем зависимости
```bash
pip install -r requirements.txt
```
запуск сервера
```bash
python main.py
```