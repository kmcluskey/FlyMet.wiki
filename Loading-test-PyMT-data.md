To load some very preliminary PyMT data into the same FlyMet pipeline, do the following:
```
$ git checkout demo
$ pipenv shell
$ python reset_data.py && python manage.py migrate && python manage.py initialisedb data/PyMT_metadata.csv data\1470_peak_cmpd_export.json data\1470_peak_int_export.json data\PyMT_config.json
$ python manage.py runserver
```

The test data used above for PyMT can be found here: https://www.dropbox.com/sh/dtlfho02k9db0hh/AADyn2aP8mQeeZCQS7jcC_Pba?dl=0