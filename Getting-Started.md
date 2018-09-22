# Getting Started

The root folder for PWAs consists of multiple separately developed features built in different projects. The following instruction will guide you through the setting up the project and running it effectively. 

## Setup 


To install all dependencies from the root PWA folder, run

```bash
$ npm install
$ npm run install-all
```

To install dependencies for an individual PWA you can use `npm run install-[folder-name]`. For example, to install dependencies for **Bar PWA**, you would run

```bash
$ npm run install-bar-pwa
```

To update dependencies for each PWA from the root folder, run

```bash
$ npm run update-all
```
This will run `npm update` in each individual PWA folder. If you only want to update one PWA, you can do so from the root folder as well as from the specific PWA folder:

```bash
// Update from the root
$ npm run update-heat-pwa
// Update from the PWA folder
$ cd heat-pwa
$ npm update
```
## Dependencies

This application has some very heavily used dependencies. In some cases, you may need to install them to your computer so that the application runs as intended. 

### JS Catalyst



### Glue 42


## Building

