Please note, for this fork, answers may be Vue-centric.

Q/A:

<details>
  <summary>Debug the test in a browser?</summary>
  
  As of Mocha-Vite-Puppeteer 1.6, either add the 'debug' flag to the npm script or simply add a config json file somewhere and point to it in the npm/npx script with the new config flag. In the config json, add the puppeteer laucnh option `{headless: false}` or `{devtools: true}` and puppeteer will display the browser that's running.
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

<details>
  <summary>isVisible() function always returns true. What's wrong?</summary>
  
  When using vue-test-utils, inside the mount() function, add `attachTo: document.body`. See [attachTo docs](https://next.vue-test-utils.vuejs.org/api/#attachto) for more details.
</details>