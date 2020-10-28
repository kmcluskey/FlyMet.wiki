1. If the structure of the DB has changed and you need to reinstall it remove everything in the migrations folder apart from `init.py`
2. Reinitialise a new DB
```
mv db.sqlite3 db.sqlite3.temp

pipenv shell

pipenv install (if any packages have changed)

python manage.py makemigrations (only if the DB structure has changed)

python manage.py migrate

python reset_data.py (remove pickled data from a previous run)

python manage.py initialisedb data/tissues_life_stages_no_whole.csv data/67_peak_cmpd_export_1.json data/67_peak_int_export.json

python manage.py collectstatic (not needed if running on DEBUG mode)

python manage.py runserver

npm run dev
```