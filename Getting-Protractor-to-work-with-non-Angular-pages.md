https://github.com/angular/protractor/blob/f52438549f7d920da1600199feaf58059d6fd692/spec/withLoginConf.js

example:
```js
describe('Firebase Spike', function() {

  beforeEach(function() {
    browser.ignoreSynchronization = true;
    browser.get('http://localhost:8080/index.html');
  });
  
  afterEach(function() {
  	browser.ignoreSynchronization = false;
  })

  it('has a name input box', function() {
    expect(element(by.id('nameInput')).isPresent()).toBe(true);
  });

  it('has a message input box', function() {
  	expect(element(by.id('messageInput')).isPresent()).toBe(true);
  })
});
```
I _think_ the `afterEach` block may be needed because I suspect that the ignoreSynchronization may be left at `false` for another subsequent test suite? And if that test suite is for an Angularjs page, that needs to be set to `true`.

Protractor is designed to run on Angular pages by default, so will look for Angular unless told otherwise, and will break if it doesn't find an Angular module.


