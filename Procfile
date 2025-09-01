web: gunicorn Student_Mgmt_Project.wsgi --log-file - 
#or works good with external database
web: python manage.py migrate && gunicorn Student_Mgmt_Project.wsgi