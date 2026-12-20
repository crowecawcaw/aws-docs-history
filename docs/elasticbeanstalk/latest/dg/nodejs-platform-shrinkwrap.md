

# Locking dependencies with npm shrinkwrap on Elastic Beanstalk

Elastic Beanstalk runs `npm install` on each deployment. If your source bundle has no `package-lock.json` or `npm-shrinkwrap.json` file, each deployment can install new versions of your dependencies. To lock them to the current versions, include either file. For example, create an `npm-shrinkwrap.json` file:

```bash
$ npm install
$ npm shrinkwrap
wrote npm-shrinkwrap.json
```

Include this file in your source bundle so that each deployment installs the same dependency versions.