### 2022.11.14
- Start off "Bookmark-hub".   
ref) 
  - [How to Make a Chrome Extension: Step-by-Step Guide](https://www.codeinwp.com/blog/how-to-write-a-chrome-extension/)
  - [Github API Documentation](https://docs.github.com/en)

### 2022.11.15
- search for Github REST API, Authorizing OAuth Apps.  
ref)
  - [Authorizing OAuth Apps](https://docs.github.com/en/developers/apps/building-oauth-apps/authorizing-oauth-apps)
  - [octokit/oauth-app docs](https://github.com/octokit/oauth-app.js/)

### 2022.11.23
- vs Code extension > Html preview
  - shortcuts : run "cmd + shift + v"

### 2022.11.24
- [docs/extensions/mv3/getstarted/](https://developer.chrome.com/docs/extensions/mv3/getstarted/)
- ERROR) chrome extension Refused to execute inline script
  - solution) [link](https://developer.chrome.com/docs/apps/contentSecurityPolicy/#relaxing), [link2](https://web.dev/csp/), [link3](https://content-security-policy.com/)

### 2022.11.25
- [injection-targets](https://developer.chrome.com/docs/extensions/reference/scripting/#injection-targets)

### 2022.12.07
- [remotely hosted code restrictions](https://developer.chrome.com/docs/extensions/mv3/mv3-migration/#remotely-hosted-code)

### 2022.12.08
- [content_scripts](https://developer.chrome.com/docs/extensions/mv3/content_scripts/)
  ```text
  Content scripts are files that run in the context of web pages. 
  By using the standard DOM, they are able to read details of the web pages the browser visits, 
  make changes to them, and pass information to their parent extension.

  Statically declared scripts are registered in the manifest under the "content_scripts" field. 
  They can include JavaScript files, CSS files, or both. 
  All auto-run content scripts must specify match patterns.
```
  
