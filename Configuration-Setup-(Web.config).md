## Introduction

[deprecated]

When [SchoDotCom](https://github.com/stoyandimov/SchoDotCom) is initially cloned, the web application project (WebUI) doesn't contain a `Web.config` file. The `Web.config` file will be automatically generated every time the application is built. The content used to generate the `Web.config` file resides in two files: `Web.Base.config` and `Web.Debug.config[.dist]`.

* `Web.Base.config` contains the default configuration required to run in a debugging mode. However, this configuration file does not include actual values specific to the different environments (like connection strings or GitHub authentication tokens, etc.) To provide these values the developer must create a `Web.Debug.config` file and use [web.config transformation file syntax] (https://msdn.microsoft.com/en-us/library/dd465326%28v=vs.110%29.aspx) (one can COPY `Web.Debug.config.dist` and use it as template). `Web.Base.config` should not be modified with values specific only to the local environment.

* `Web.Debug.config.dist` contains `Web.config file transformation` syntax for the database connection strings and some other values that are specific for the local environment.

**NOTE**: The `Web.Debug.config.dist` should not be modified or renamed but rather copied to `Web.Debug.config`. `Web.Debug.config` and `Web.config` are ignored by GIT and will therefore be not version controlled. However, `Web.Debug.config.dist` is.

The developer is also free to provide any configuration transformations but be aware that those transformations will not be applied to production unless they are included in the `Web.Base.config`.

## Why not Web.config by default
`SchoDotCom` relies on configuration to supply sensitive information like usernames, passwords, etc. Every development environment has it's own database connection stings and would require every developer to update the `Web.config` file. Since the `Web.config` would be version controlled this would cause troubles for developers to keep an own version of `Web.config`. 

With the above solution the default configuration is `Web.Base.config` and everything specific to the development environment should be provided in a `Web.Debug.config` file (as `Web.Debug.config` files are ignored by GIT). Upon build, the two files get merged to generate a `Web.config` file.

## How does it work?
The project file of the web application ([SchoDotCom.WebUI.csproj](https://github.com/stoyandimov/SchoDotCom/blob/master/src/SchoDotCom.WebUI/SchoDotCom.WebUI.csproj)) contains a `build action` that will apply transformation from a file based on the `Configuration` selected in Visual Studio (`Debug` by default). When the project is built, the last step is applying transformation from `Web.[ConfigName].config` to `Web.Base.config` and save the outcome into `Web.config`. With that said, in order to to see a `Web.config` file in the project folder and solution, the developer needs to first build the project when it is initially cloned. 