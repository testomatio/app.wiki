Testomat.io frequently asked questions:

### Well, I don't understand what the purpose of testomat.io and how to use it?!
Testomat.io is a management system for automated tests. We consider a few use cases of how it may help teams and companies.
1. Tests planning:
   - 
1. Tests development: 
   - Some write manual tests for further automation and you need to synchronize it.
1. Tests execution:
1. Tests reporting:
1. Teamwork on software testing:
   - someone write test other develop it
1. Maintenance: 
   - You have a lot of automated tests and you need to supported it. 
1. Management:
   - Your manager wants to understand what is done with automated tests.
   - You need your manager to have one system to track manual tests and automated tests. 

Also we are in active development to add:
- 1
- 2
- 3


### Should I edit all automated tests to bind it to testomat.io descriptions?
No. In fact, no need to edit all tests. You need to be sure the names are the same. That's all.
You can import all your tests as it's and execute them, it should be matched by test names.
No extra work should be done.
However, there may be a case where names are different in testomat.io and source but tests should be matched than ID should be used.
Check more details here https://github.com/testomatio/app/issues/133

### How to allow run automated test with testomat.io reporter only in the CI?
That is implementation for Jest framework.
```js
// inside jest.config.js
if (process.env.CI) {
  module.exports.reporters = ['default', ['./node_modules/@testomatio/reporter/lib/adapter/jest.js', { apiKey: process.env.TESTOMATIO }]],
}
```
Please check more details here https://github.com/testomatio/app/issues/133