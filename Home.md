## grunt build error
```
Running "imagemin:dist" (imagemin) task
    Warning: Error: spawn SmartPlug/node_modules/optipng-bin/vendor/optipng ENOENT in file client/assets/images/logo.png Use --force to continue.
```

> Solution: Re-install **optipng-bin**

```
$ sudo npm uninstall optipng-bin

$ sudo npm install optipng-bin
```