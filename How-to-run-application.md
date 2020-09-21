## First run preparations
1. Set environment variables:
  
   1) BET_SCANNER_DATABASE_URI = postgresql://{username}:{password}@localhost:{port}/bet_scanner
   2) CHROMEDRIVER_PATH = path to chromedriver.exe
   3) GOOGLE_CHROME_BIN = path to chrome.exe

2. Init database:

    `$ python manage.py create_db`

3. Install node modules:
    
    `$ cd static`
    
    `$ npm install`

## Run application

In order to start server run:

`$ python manage.py runserver`

application will be running on http://127.0.0.1:5000/

To start frontend in development mode run:
`$ npm start`

To build frontend run:

`$ npm run build:production`