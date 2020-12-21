# Installing Entitas Redux
Using this library in your project can be done in three ways:

## Install via OpenUPM
The package is available on the [openupm registry](https://openupm.com/). It's recommended to install it via [openupm-cli](https://github.com/openupm/openupm-cli).

```
openupm add com.jeffcampbellmakesgames.entitasredux
```

## Install via GIT URL
Using the native Unity Package Manager introduced in 2017.2, you can add this library as a package by modifying your `manifest.json` file found at `/ProjectName/Packages/manifest.json` to include it as a dependency. You will need to have Git installed and available in your system's PATH.

#### Adding the dependencies manually

See the example below on how to reference it.

```
{
	"dependencies": {
		...
		"com.jeffcampbellmakesgames.genesis" : "https://github.com/jeffcampbellmakesgames/genesis.git#release/stable",
		"com.jeffcampbellmakesgames.entitasredux" : "https://github.com/jeffcampbellmakesgames/entitas-redux.git#releases/stable",
		...
	}
}
```
#### Adding the dependencies using the Unity editor

Open the package manager in the Unity editor. You can follow [these instructions](https://docs.unity3d.com/Manual/upm-ui-giturl.html) on how to install the dependencies.

The url for Genesis is

> https://github.com/jeffcampbellmakesgames/genesis.git#release/stable

The url for Entitas-Redux is

> https://github.com/jeffcampbellmakesgames/entitas-redux.git#releases/stable

## Install via classic `.UnityPackage`
The latest release can be found [here](https://github.com/jeffcampbellmakesgames/entitasredux/releases) as a UnityPackage file that can be downloaded and imported directly into your project's Assets folder.

**Note:** If you install EntitasRedux using a `.UnityPackage` you must also grab the latest release of Genesis as well from [here](https://github.com/jeffcampbellmakesgames/Genesis) as it is not included. For better dependency handling, I would recommend using OpenUPM instead.