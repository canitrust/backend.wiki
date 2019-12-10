Follow these steps to write your own test case and contribute it to CanITrust.in:

## Preparation
### Docker host
To be able to locally run the test cases and make sure your code runs, you will need a local docker and docker-compose installation. To test whether you have docker installed, enter
```
docker --version
docker-compose --version
```
If one of these commands does not return a version number, please follow one of these guides to install docker and docker-compose:
* Linux: https://docs.docker.com/install/linux/docker-ce/ubuntu/ and https://docs.docker.com/compose/install/
* Mac: https://docs.docker.com/docker-for-mac/install/
* Windows: https://docs.docker.com/docker-for-windows/install/

## Example test case
### Clone the repo
```
git clone git@github.com:canitrust/backend.git
cd backend
```

### Example code
Our test cases are located in the `testcases` directory. 
```
cd testcases
```

It makes sense to first check out the structure of an existing test case, e.g.
```
cat case6.py
```

Each test case needs to import and subclass the base test case and have an `__init__` method:
```python
from testCase import TestCase
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.common.by import By

class Case6(TestCase):

    def __init__(self):
        TestCase.__init__(self)
        self.testCaseNum = 6
```

The interesting part is the method `executeTest()` where we implement the actual test using Selenium:
```python
    def executeTest(self, webDriver):
        webDriver.get("https://ssl.test-canitrust.com")
        WebDriverWait(webDriver, 10).until(EC.presence_of_element_located((By.TAG_NAME, 'body')))
        cookies = webDriver.get_cookies()
        webDriver.close()
        self.data = { 'data_cookies': cookies }
        return 1
```
As you can see, the test case performs the following steps:
1. Call the URL `https://ssl.test-canitrust.com`.
2. Wait until the page is loaded.
3. Get the cookies set by the page.
4. Close the webdriver.
5. Pass the cookies as test results to the evaluation step by setting them to `self.data`.

Another interesting part is the method `evaluate()` where we convert the test data into test results:
```python
    def evaluate(self):
        result = 0
        for cookie in self.data['data_cookies']:
            if cookie['name'] == 'cookie0':
                if cookie['value'] == 'value1':
                    result = 2
                else:
                    result = 3
        self.result = result
```

Here, the following steps are happening:
1. Search for a cookie named 'cookie0' in the test data. If no such cookie exists, the test result is `0`.
2. Check whether its value is 'value1'. if yes, the test result is `2`. Otherwise, the test result is `3`.

The test result numbers assigned will later decide in which colour the test result will be displayed in the frontend.

### Run the example locally
To spin up the test environment and take the example code for a run locally, do the following:
```
cd ..
./driver.sh runlocal -t 6
```

This will build all the necessary docker containers and start them. You should see some output similar to this:
```
Creating network "backend_default" with the default driver
2019-12-10 06:43:33,307 - __main__ - INFO - Run Test Cases
2019-12-10 06:43:33,316 - __main__ - INFO - Environment: Local
2019-12-10 06:43:33,317 - __main__ - INFO - List test cases:['6']
2019-12-10 06:43:33,318 - __main__ - INFO - AMOUNT_LOCAL_TESTS:1
2019-12-10 06:43:33,318 - __main__ - INFO - LOCAL_TESTS:['6']
2019-12-10 06:43:33,322 - __main__ - DEBUG - Wait for dns_server and test_app containers up...
[...]
2019-12-10 06:43:42,970 - __main__ - INFO - Local tests running OK: ['6']
2019-12-10 06:43:42,971 - __main__ - INFO - Local tests running Fail: []
2019-12-10 06:43:42,972 - __main__ - INFO - (*) TEST SUMMARY
+--------+---------------+---------+---------+--------+----------------------------------------------------------------+
| Case # |    Browser    | Version | Elapsed | Result |                          Data                                  |
+--------+---------------+---------+---------+--------+----------------------------------------------------------------+
|   6    | Firefox/Gecko |  latest |   0.8   |   3    | {'data_cookies': [{'name': 'cookie1', 'value': 'value1',...}]} |
+--------+---------------+---------+---------+--------+----------------------------------------------------------------+
Driver DONE
```
Congratulations, you ran your first local test.

## Write your own test case
### Preparation for your own test case
Create a new test case file:
```
cd testcases
touch mynewtestcase.py
```

Then open the file `map.json` and give your test case a unique number:
```json
...
    "23": {
        "modulename": "case23",
        "filename": "mynewtestcase.py"
    },
...
```

# Test case code
Now let's write some code! Open your test case file in your favourite editor:
```
vim mynewtestcase.py
```