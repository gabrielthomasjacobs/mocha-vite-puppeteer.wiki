Q/A:

<details>
  <summary>Debug the test in a browser?</summary>
  
  [From Larsthorup's comment:](https://github.com/larsthorup/mocha-vite-puppeteer/issues/7#issuecomment-867923013)
  Thank you for you question, this should be possible!

  It is not supported at the moment though. You can "hack" it by:

  Copy test.html to test_debug.html and add
  mocha.run(); after the "import.meta.globEager"
  <div id="mocha"></div>
  Edit node_modules/mocha-vite-puppeteer/cli.js and set debug = true;
  Then run "npm test" (which runs mocha-vite-puppeteer
  Then open http://localhost:3001/test_debug.html in an ordinary browser.
  ...

  It will look something like this:
  ![](https://user-images.githubusercontent.com/1202959/123326164-2c6b1700-d539-11eb-8b83-f5d5a50e8105.png)
</details>