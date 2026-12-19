# QA Testing Project

## UI Automation (Selenium + PyTest)
Tests on saucedemo.com: valid login, invalid password, locked user, add to cart. Uses explicit waits to avoid flaky tests.
Run: pip install selenium pytest, then pytest -v

## API Testing (Postman)
Tests on jsonplaceholder.typicode.com with automated status assertions:
- GET /posts/1 returns 200
- POST /posts returns 201
- GET /posts/9999 returns 404 (negative test)
Screenshots are in the screenshots folder.

## Tools
Python, Selenium, PyTest, Postman
