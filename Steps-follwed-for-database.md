* Create Virtual Environment - python -m venv

* Activate the environment

* Upgrade pip and setuptools - python -m pip install --upgrade pip , pip install setuptools --upgrade setuptools

* Install Pyramid - pip install "pyramid==1.7.3", pip install SQLAlchemy

*  Create a project - pcreate -s alchemy project-name, cd project-name

* Install project in development mode - pip install -e .

* Installing test requirements - pip install -e ".[testing]"
  easy_install error - Download ez_setup.py and run it - python ez_setup.py
  
* Test coverage command - py.test --cov --cov-report=term-missing

*    Scaffolds include configuration defaults for py.test and test coverage. These configuration files are pytest.ini and .coveragerc, located at the root of your package. Without these defaults, we would need to specify the path to the module on which we want to run tests and coverage.
  
* py.test --cov=projectname --cov-report=term-missing projectname\tests.py -q

* Configure database MySQL in development.ini
*  sqlalchemy.url = mysql+pymysql://root:root@localhost:3306/sampledb (should create sampledb database in mysql) sqlalchemy.pool_recycle = 3600

* Install either MySQLdb module(not supported in Python 3.5.2). Install PyMySQL - pip install pymysql

* Initializing the database
  initialize_projectname_db development.ini
    
* Start the application - pserve development.ini if you want to reload - pserve development.ini --reload

*  Open http://localhost:6543/ in browser.