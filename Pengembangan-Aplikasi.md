## 1. Clone Repository
```sh
git clone https://github.com/mashanz/openppdb.git
cd openppdb
```

## 2. Install Virtual Environment
Kami menggunakan [`Miniconda3`](https://repo.anaconda.com/) sebagai virtual environment

## 3. Buat dan aktivasi virtual environment
```sh
conda create -n venv37 python=3.7
conda activate venv37
```


## 4. Install dependencies
```sh
python -m pip install -r requirements.txt
```

## 5. Persiapan Assets dan database
```sh
python ./manage.py collectstatic
python ./manage.py makemigrations
python ./manage.py migrate
```

## 6. Menjalankan Server
```sh
python ./manage.py runserver 0.0.0.0:80
```

## 7. Membuka aplikasi
```
Buka browser dan jalankan http://localhost/
```