Testomat.io frequently asked questions:

### Well, I didn't really understand what the purpose of testomat.io and how to use it?!

answer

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