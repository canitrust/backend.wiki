Follow these steps to write your own test case and contribute it to CanITrust.in:

## Preparation
### Docker host
To be able to locally run the test case and make sure your code runs, you will need a local docker and docker-compose installation. To test whether you have docker installed, enter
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

The interesting parts are the method `executeTest()` where we implement the actual test using selenium:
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
5. Pass the cookies as test result to the evaluation step by setting them to `self.data`.

The other interesting part is the method `evaluate()` where we convert the test data into a test result:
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
bash -c './test-local.sh -t 6'
```

This will build all the necessary docker containers and start them. You should see some output similar to this:
```
driver        | Running test with local pre-defined driver!
driver        | Testcase number: 6, running local geckodriver
driver        | Successfully run testcase: Case 6, result:
driver        |  {"isBeta": false, "platform": "Ubuntu(Linux)", "result": 3, "testCaseNum": 6, "date": "2019-05-28T08:54:31Z", "elapsedTime": 9.764208555221558, "data": {"data_cookies": [{"value": "value1", "path": "/", "domain": ".test-canitrust.com", "name": "cookie1", "secure": false, "httpOnly": false}, {"value": "value2", "path": "/", "domain": ".test-canitrust.com", "name": "cookie0", "secure": false, "httpOnly": false}]}, "os_version": "16.04", "browser": "Firefox/Gecko", "version": "latest"}
driver        | Finished running locally!
driver exited with code 0
```
Congratulations, you ran your first local test.

## Write your own test case
### Preparations for your own test case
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