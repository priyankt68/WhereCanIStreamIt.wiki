### Cloning the repository

```
git clone https://github.com/priyankt68/WhereCanIStreamIt.git
cd WhereCanIStreamIt
```

### Creating virtualenv

```
python3 -m venv streamvenv
source streamvenv/bin/activate
cd src
pip install -r requirements.txt
python manage.py runserver
```

### Create migrations
```
python manage.py makemigrations
python manage.py migrate
```

### Load initial data

`catalogue` app contains intial data to be loaded as [fixtures](https://docs.djangoproject.com/en/2.0/howto/initial-data/).

```
python manage.py loaddata initial_data.json
```

### Create a user for Django Admin
```
python manage.py createsuperuser
```
