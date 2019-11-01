Be sure that Npm is installed. You can find how to install npm (node) [here](https://nodejs.org/en/).

## Clone and Install Dependencies
```
git clone https://github.com/Kylart/KawAnime
```
```
cd KawAnime/
```
### Install dependencies
```
npm install
```
## Start app
### Development
```
npm run dev
```
### Lint
```
npm run lint
```

## Testing
To run tests, you have to build a production ready bundle:
```
npm run pack
```

then simply run
```
npm run test
```

## Generating distributable apps
This feature uses [electron-builder](https://github.com/electron-userland/electron-builder).

Find help to use it on your platform
[here](https://github.com/electron-userland/electron-builder/wiki/Multi-Platform-Build).

Run the following, Replace ``[DISTRO]`` with one of the following:

all:`` ``, 

macOS:``:mac``, 

linux:``:linux``, 

windows:``:win``
```
npm run dist[DISTRO]
```


Distributable will then be in the `dist` folder.