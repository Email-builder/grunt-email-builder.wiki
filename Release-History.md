## 3.0.0
- Extracted core library into [email-builder-core](https://github.com/Email-builder/email-builder-core) which uses Juice 1.0.0 to inline css. 
- Supports Node v0.12
- Doesn't support all juice options. View [email-builder-core options](https://github.com/Email-builder/email-builder-core#options)
- `data-ignore="ignore"` attribute is replaced with `data-embed` and `data-embed-ignore`
- Fixes issue [39](https://github.com/Email-builder/grunt-email-builder/issues/39) - Error thrown on Node v0.12.0 
- Fixes issue [38](https://github.com/Email-builder/grunt-email-builder/issues/38) - encodeSpecialChars not working
- Fixes issue [36](https://github.com/Email-builder/grunt-email-builder/issues/36) - Data-ignore on links to web fonts does not work
- Fixes issue [35](https://github.com/Email-builder/grunt-email-builder/issues/35) - Error during install
- Resolves issue [33](https://github.com/Email-builder/grunt-email-builder/issues/33) - Don't change the order of styles with data-ignore="ignore"  

2.0.2
- Can now pass in [Juice options](https://github.com/andrewrk/juice#juicefilepath-options-callback) into options config
- Using Bluebird promise lib instead of async lib
- Link tags within conditional comments will be put into a style tag. Fixes [#19](https://github.com/yargalot/Email-Builder/issues/19)
- Added emailTest.transport option for users that might want to use a different transport method

2.0.1
- Using juice2 which is an up-to-date version of juice
- Removing options.doctype because juice2 handles this
- Added options.delay
- Added more logging information about a test. Fixes [#16](https://github.com/yargalot/Email-Builder/issues/16)
- Handles tests with duplicate names a little better by adding +1 to duplicate title

### [2.0.0](https://github.com/yargalot/Email-Builder/issues?milestone=1&page=1&state=closed)
- Send yourself a test email with options.emailTest
- Update to grunt 4.4
- Update Dependencies
- Change gruntfile to coffeescript

### Previous Updates
- 1.1.5 Allow options.litmus to run multiple tests
- 1.1.0 Added options.doctype and options.encodeSpecialChars.
- 1.0.0 Removed data-placement attribute in place of data-ignore. Improved options.litmus to send new versions of existing tests instead of creating new test.
- 0.0.3 Inline css from style tags
- 0.0.22 Bug Fixes
- 0.0.2 Upgrade to grunt 0.4
