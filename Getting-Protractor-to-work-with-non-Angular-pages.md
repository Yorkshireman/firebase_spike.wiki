https://github.com/angular/protractor/blob/f52438549f7d920da1600199feaf58059d6fd692/spec/withLoginConf.js

example:
`describe('Firebase Spike', function() {`
  `it('has a name input box', function() {`
    `browser.ignoreSynchronization = true;`
    `browser.get('http://localhost:8080/index.html');`

    `expect(element(by.id('nameInput')).getText()).`
    `toEqual('5');`
  `});`
`});`

Not sure if that is set back to `false` after the test?

