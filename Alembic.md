Alembic is used as db version manager.

* If start working with app for the first time run:

`$ python manage.py create_db`
 
 it will create all tables in database.

* After making changes to model classes in python, run:

 `$ python manage.py migrate`

 this will create file with new version in migrations folder.

* To apply changes to database run:

`$ python manage.py upgrade`

* If error 'Target database is not up to date.'

`$ python manage.py db stamp head`

