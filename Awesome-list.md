## Development platforms
- [NodeJS](https://nodejs.org/en/)

## Programming languages
- [Typescript](https://www.typescriptlang.org/)

## IDE
- [Webstorm](https://www.jetbrains.com/webstorm/)
### Plugins


## SDK, devtools
### System packages
- [Scoop](https://scoop.sh/) - package management on Windows

#### Apps
- windows-terminal

#### CLI
- nvm
- busybox
- aws
- docker
- minikube
- skaffold
- ngrok
- pwsh

### WSL

**Install**

```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

**Download**
- https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi
- https://github.com/vladyslavvolkov/my-pc/releases/download/20200623/ubuntu.zip

**Configure**
```powershell
wsl --set-default-version 2
```

### Hot-Reload, Build
- [Webpack](https://webpack.js.org/) - complex apps
- [Parcel](https://parceljs.org/) - simple apps

### Package management
- [Yarn 2](https://yarnpkg.com) - Primary default option

#### Yarn plugins
- [Typescript](https://github.com/yarnpkg/berry/tree/master/packages/plugin-typescript) for automatic `@types` exposion
- [Workspace tools](https://github.com/yarnpkg/berry/tree/master/packages/plugin-workspace-tools) for bulk workspace operations Lerna monorepo-style 
- [Version](https://github.com/yarnpkg/berry/tree/master/packages/plugin-workspace-tools) for bulk workspace operations Lerna monorepo-style 

## Client-side frameworks
- [React](https://reactjs.org/)

## UI component frameworks
- [Antd](https://ant.design/)

## Client-side recommended dependencies
### React components
|Name|Description|
|----|-----------|
|[Responsive](https://www.npmjs.com/package/react-responsive)|media queries, breakpoints, mobile layout|
|[Slick](https://github.com/akiran/react-slick)|carousels, slides, swipers|
|[Copy to Clipboard](react-copy-to-clipboard)||
|[Icons](https://github.com/react-icons/react-icons)||
|[Helmet](https://github.com/nfl/react-helmet)|document head manager (title, description, keywords, links, meta)|
|[QR Code](https://github.com/zpao/qrcode.react)|Component to generate QR codes.|
|[Intl](https://github.com/yahoo/react-intl)|Localization, date formatting, numbers, translations|
|[Markdown](http://rexxars.github.io/react-markdown/)|Markdown renderer|
|[Syntax Highlighter](https://github.com/conorhastings/react-syntax-highlighter)|Source code syntax highlighter|