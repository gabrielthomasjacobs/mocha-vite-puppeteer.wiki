
Q/A:

<details>
  <summary>Debug the test in a browser?</summary>
  
  There are a few ways to do this:  

  **Method 1**
  Edit node_modules/mocha-vite-puppeteer/cli.js and change the line that calls `puppeteer.launch()` to be `puppeteer.launch({headless: false})`
  This will display the browser that the specs run on.

  Then define the following function directly after the mochaprotocalplayer function:
```
  function delay(time) {
    return new Promise(function(resolve) { 
      setTimeout(resolve, time)
    });
  }
```
  Lastly, after the
  `await page.goto(address, { waitUntil: 'domcontentloaded' });`
  code, add the following line:
  `await delay(20000);`

  This will delay the spec execution by 20 seconds, allowing you to open the sources in the browser and place a breakpoint where needed.

  **Method 2**
  [From Larsthorup's comment:](https://github.com/larsthorup/mocha-vite-puppeteer/issues/7#issuecomment-867923013)  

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


<details>
  <summary>Add Chai with should syntax support?</summary>
  
  Modify the test.html file to:  
  
    <script src="node_modules/chai/chai.js"></script>
    
    <script type="module">  
      import "mocha";  
      chai.should();  
      mocha.setup({ "ui": "bdd" });  
    </script>
    

   Additionally, you can add

    <script src="node_modules/sinon-chai/lib/sinon-chai.js"></script>
    <script src="node_modules/sinon/pkg/sinon.js"></script>
    
   After the chai script (before the module script) to enable sinon and sinon-chai support.
</details>