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

Using [http-server](https://www.npmjs.com/package/http-server) we can launch our PWAs in production mode. This provides us with an excellent tool for testing and tweaking the production build of our application without having to [build](https://github.com/EikosPartners/pwas/wiki/Getting-Started/#building) it first. As with installing and updating, we have also made serving this development version of the application quick and easy.

If you wish to serve every PWA from the root directory, run the following command in your console:

```bash
$ npm run serve-all
```

This will navigate into each PWA directory and serve the development build using http-server. If you wish to serve a specific PWA, use the `$ npm run [folder-name]`. For example, to serve the **Pie PWA**,

```bash
$ npm run pie-pwa
```

**Important Note** For optimal control over the PWAs and server, the server must be run separately. We wrote a command that allows you to run the server from the root directory using [nodemon](https://nodemon.io/):

```bash
$ npm run server
```

With the server and PWAs running, you will be able to easily test features and functionality using this light-weight build. 


### Building 

To test the full build of the application you must first execute the `$ npm run build` command for each PWA. To build a specific PWA from the root directory:

```bash
$ npm run build-[folder-name]
```

To build each of the PWAs at once:

```bash
$ npm run build-all 
```

> **NOTE**: Building the application package takes much longer than simply serving it. It may take several minutes. 

Once the build is complete, serve all of the built PWAs using the following command:

```bash
$ npm run run-all-built
```

Or, to run the built version of a specific PWA execute `$ npm run [folder-name]-built`. For example, run the built version of the **Bar PWA**:

```bash
$ npm run bar-pwa-built
```

> **NOTE**: it is important to execute our scripted commands because they specify which localhost port to serve to. Without the correct port, the PWAs could have issue connecting to the server. 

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


