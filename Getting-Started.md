# Getting Started

The root folder for PWAs consists of multiple separately developed features built in different projects. The following instruction will guide you through the setting up the project and running it effectively. 

- [Setup](https://github.com/EikosPartners/pwas/wiki/Getting-Started/#setup)
  - [Installing](https://github.com/EikosPartners/pwas/wiki/Getting-Started/#installing)
  - [Updating](https://github.com/EikosPartners/pwas/wiki/Getting-Started/#updating)
  - [Serving](https://github.com/EikosPartners/pwas/wiki/Getting-Started/#serving)
  - [Building](https://github.com/EikosPartners/pwas/wiki/Getting-Started/#building)
- [Dependencies](https://github.com/EikosPartners/pwas/wiki/Getting-Started/#dependencies)


## Setup 

After cloning this project from GitHub, navigate to the root directory: `pwas/`.

You will notice that this folder includes several separately developed projects, each containing a unique and independent micro frontend PWA. To simplify the execution of the application, we have [scripted](https://github.com/EikosPartners/pwas/blob/master/package.json) a number of commands that you can run in the CLI of the root directory. 

### Installing

To gain access to these commands, run:

```bash
// In the top level pwas/ directory
$ npm install
```

Next, install all of the [dependencies](https://github.com/EikosPartners/pwas/wiki/Getting-Started/#dependencies) in each of the PWAs stored in `pwas/`. Using the script we provided you can simply run:

```bash
$ npm run install-all
```

This command will automatically run the following command sequence for each pwa directory in `pwas/`:

```bash
$ cd [pwa-directory]
$ npm install
```

In situations where you only wish to install the dependencies of a specific directory, use `$ npm run install-[folder-name]`. For example, to install dependencies for **Bar PWA**, you would run

```bash
$ npm run install-bar-pwa
```
### Updating

To update the dependencies for each PWA from the root folder, run

```bash
$ npm run update-all
```
This will run the following command sequence for each individual PWA directory:

```bash
$ cd [pwa-directory]
$ npm update
```

If you only want to update the dependencies of a specific PWA, you can do so by running `$ npm run update-[pwa-folder]`. For example, to update dependencies for **Heat PWA**, you would run

```bash
$ npm run update-heat-pwa
```

### Serving

### Building 

## Dependencies

This application has some very heavily used dependencies. In some cases, you may need to install them to your computer so that the application runs as intended. 

### JS Catalyst

[JSCatalyst](https://github.com/EikosPartners/jscatalyst/wiki) is an open source Vue component toolkit designed to build realtime dashboards and chart visualizations that are highly customizable and functional. We used JSCatalyst to provide stunning interactive data visualizations to several of our PWAs, allowing users to better understand and represent their data.  

As one of the primary packages used in this application, installing it to your computer is necessary to run the application at this juncture. To install JSCatalyst globally, run the following installation:

```bash
$ npm install -g jscatalyst
```

After successfully installing JSCatalyst, make sure to reinstall it into the application at the root directory using: 

```bash
$ npm run install-all
```

### Glue 42


