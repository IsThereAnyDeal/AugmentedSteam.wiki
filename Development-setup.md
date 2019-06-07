1. [Clone](https://help.github.com/en/articles/cloning-a-repository) the [Augmented Steam repository](..)

2. Copy the file `[AS_Root]/js/config_template.js` to the same folder and name it `config.js`.

3. Replace the `Config` object with:
```
let Config = {

    ApiServerHost: "https://esapi.isthereanydeal.com",
    CdnHost: "https://es.isthereanydeal.com",
    PublicHost: "//es.isthereanydeal.com",

};
```

***

### Chrome

4. Open the extensions page via the address bar by visiting `chrome://extensions`

![Chrome address bar](https://i.imgur.com/UlacMuL.png)

5. Enable the developer mode

![Chrome developer mode](https://i.imgur.com/ZT6Uk04.png)

6. Click on "Load unpacked" and select the root folder of your clone

![Chrome "Load unpacked"](https://i.imgur.com/w563C6C.png)

You can now modify the code and test it by reloading the extension.

![Chrome reload](https://i.imgur.com/mfqBsKo.png)

***

### Firefox

4. Open the extensions page via the address bar by visiting `about:debugging`

![Firefox address bar](https://i.imgur.com/M0nWT2B.png)

5. Click on "Load temporary Add-on..." and select the `manifest.json` located in the AS root folder

![Firefox "Load Temporary Add-on..."](https://i.imgur.com/M4UM1jg.png)

You can now modify the code and test it by reloading the extension.

![Firefox reload](https://i.imgur.com/oGa99Oi.png)