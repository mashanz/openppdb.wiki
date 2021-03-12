## 1. Clone Repository
```sh
git clone https://github.com/mashanz/openppdb.git
cd openppdb
```

## 2. Install dependencies
```sh
python -m pip install -r requirements.txt
```

## 3. Persiapan Database
```
python ./manage.py makemigrations
python ./manage.py migrate
```

## 4. Menjalankan Server
```
python ./manage.py runserver
```