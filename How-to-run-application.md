## First run preparations
1. Set environment variables:
  
   1) BET_SCANNER_DATABASE_URI = postgresql://{username}:{password}@localhost:{port}/bet_scanner
   2) CHROMEDRIVER_PATH = path to chromedriver.exe
   3) GOOGLE_CHROME_BIN = path to chrome.exe

2. Install python dependencies:

        $ pip install -r requirements.txt

3. Init database:

        $ python manage.py create_db

4. Install node modules:
    
        $ cd static
    
        $ npm install

## Run application

### After pulling latest changes from repo you might need to update database and node modules.

* To update database run:

        $ python manage.py upgrade

 * To update node modules run:

        $ npm install

### Start application in production mode
1. To build frontend in production mode run:

        $ npm run build:production

2. To start server run:

       $ python manage.py runserver

    application will be running on http://127.0.0.1:5000/

### Start application in development mode
1. Start flask server in development mode in IDE (see how to set up https://www.jetbrains.com/help/pycharm/run-debug-configuration-flask-server.html)
2. To start frontend in development mode run:
    
        $ npm start

    application will be running on http://localhost:3000/