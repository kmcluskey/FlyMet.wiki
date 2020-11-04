Here we'd clone FlyMet into another folder called 'FlyMet-WIP'

> git clone https://github.com/kmcluskey/FlyMet.git FlyMet-WIP

> cd FlyMet-WIP

Install Python and nodejs dependencies, build the bundles.

> pipenv install

> yarn

> yarn run dev (then quit it)

Copy environmental file from an existing FlyMet project

> cp ../FlyMet/.env .

Make sure you're on the branch you want, otherwise do `git checkout` to switch to the right branch.
Run the whole pipeline using the test data. Wait until it's done.

> pipenv shell

> python reset_data.py && python manage.py migrate && python manage.py initialisedb data\tissues_life_stages_combine_whole_flymet3.csv data\1301_peak_cmpd_export.json data\1301_peak_int_export.json

..on a Mac
> python reset_data.py && python manage.py migrate && python manage.py initialisedb data/tissues_life_stages_combine_whole_flymet3.csv data/1301_peak_cmpd_export.json data/1301_peak_int_export.json


