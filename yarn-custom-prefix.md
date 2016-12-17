Set npm prefix first:

https://github.com/tadeugr/tadeugr-howto/wiki/NPM-fix-permissions

Make sure the path is OK:
```
npm config get prefix
```

For temporary use, run:
```
yarn global add jshint --prefix $(npm config get prefix)
```

Or edit your .bashrc file and add:
```
prefix=$(npm config get prefix)
```