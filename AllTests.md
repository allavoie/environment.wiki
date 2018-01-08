````
const assert = require('chai').assert;`
`const sinon = require('sinon');`
`const proxyquire = require('proxyquire').noCallThru();`

`let configObject;`
`const setup = () => {`
  `configObject = {`
  `};`

  `const config = function () {`
    `return configObject;`
  `};`

  `const requestPromiseNative = sinon.stub();`

  `const mocks = {`
    `config,`
    `requestPromiseNative,`
  `};`

  `const mocksMapping = {`
    `'../config/config': mocks.config,`
    `'request-promise-native': requestPromiseNative,`
  `};`

  `const Service = proxyquire(`
    `'../../.../file',`
    `mocksMapping,`
  `);`
  `return {`
    `Service,`
    `mocks,`
    `mocksMapping,`
    `configObject,`
  `};`
`};`

`describe('Call service', () => {`
   `it('should return a success', (done) => {`
     `const aSetup = setup();`
     `setup.mocks.requestPromiseNative.resolves({ success: true });`
     `promise.then((retval) => {`
       `sinon.assert.called(setup.mocks.requestPromiseNative);`
       `sinon.assert.calledWith(`
         `setup.mocks.requestPromiseNative,`
         `sinon.match(createRequestObject(`
            ...
         `)),`
       `);`
       `assert(retval.success === true);`
       `done();`
     `});`
   `});`
`});`
````
