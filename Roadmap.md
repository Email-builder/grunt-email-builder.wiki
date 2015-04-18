## Upcoming 3.0.0
- Extracted core library into [email-builder-core](https://github.com/Email-builder/email-builder-core) which uses Juice 1.0.0 to inline css. 
- Supports Node v0.12
- Doesn't support all juice options. View [email-builder-core options](https://github.com/Email-builder/email-builder-core#options)
- `data-ignore="ignore"` attribute is replaced with `data-embed` and `data-embed-ignore`
- Fixes issue [39](https://github.com/Email-builder/grunt-email-builder/issues/39) - Error thrown on Node v0.12.0 
- Fixes issue [38](https://github.com/Email-builder/grunt-email-builder/issues/38) - encodeSpecialChars not working
- Fixes issue [36](https://github.com/Email-builder/grunt-email-builder/issues/36) - Data-ignore on links to web fonts does not work
- Fixes issue [35](https://github.com/Email-builder/grunt-email-builder/issues/35) - Error during install
- Resolves issue [33](https://github.com/Email-builder/grunt-email-builder/issues/33) - Don't change the order of styles with data-ignore="ignore"