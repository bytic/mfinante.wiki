
It is recommended that you use Composer to install PHP PhantomJS. 
First, add the following to your project’s composer.json file:
``` composer.json
#composer.json

"scripts": {
    "post-install-cmd": [
        "ByTIC\\MFinante\\Composer\\PhantomInstaller::installPhantomJS"
    ],
    "post-update-cmd": [
        "ByTIC\\MFinante\\Composer\\PhantomInstaller::installPhantomJS"
    ]
}
```

Finally, install the library from the root of your project:
``` bash
$ composer require bytic/mfinante
```