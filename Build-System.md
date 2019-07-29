# Overview

The behavior build process is a four phases operation
- Initialization 
- Collection
- Building
- Metadata Generation


# Initialization

Initialization has three steps
1. Ultimate build configuration
2. Building what resolution
3. Ensuring the necessary build directory structure exists
   

#### Ultimate build configuration

The ultimate build configuration is created in combination with user supplied cli options using the following steps

 1. If a config was specified using `-c, --config` it is used 
 2. If the default config exists in the current working directory of the commands it used 
 3. Otherwise the path to the behavior file or dir (`-b, --build [fileOrDir]`) is used and the six config values are set to the project defaults 

When a config file is used each of the six values from the config file are resolved as follows 
- if the key exists and value is relative, make absolute by resolving it against the directory containing the config file
- if the key exists and is absolute, use key value
- if key does not exist use project default value
  - build, dist: `<directory containing config>/<name>`
  - lib, tsconfig: projects default value
  - metadata: placed in current working directory 
  
 
Once the ultimate build configuration has been created, the build process proceeds to the next step.



#### Building what resolution

The determination for what is being built is done using the value for the `-b, --build` cli option and that value can be one of two types
- `boolean`: build all behaviors found in the value for the `behaviors` key from the supplied build config 
- `string`: path to a directory containing behaviors or a single behavior file to be built

When the value for build is `boolean` 
- If the directory supplied via the `behaviors` config key exists, the what is being built is that directory and the initialization process contains to the next step
- Otherwise the directory supplied via the `behaviors` config key does not exist the build process is ended

When the value for build is a `string` and an absolute path 
- If the path exists, the what is being built is that directory or file and the initialization process contains to the next step
- Otherwise the path does not exist the build process is ended

When the value for build is a `string` and an relative path, it is resolved in the following order
1. using the value as is resolved using node's relative path resolution algorithm (`resolvedPath`)
2. using the value as is + supplied configs behavior dir or projects default behavior dir
3. using the value as is + the current working directory
4. using `resolvedPath` joined with the supplied configs behavior dir or projects default behavior dir
4. using `resolvedPath` joined with the current working directory

If any of the absolute paths described above exist the what is being built is the resolved path and the initialization process contains to the next step otherwise the build process is ended


#### Ensuring the necessary build directory structure exists

The final step in the initialization process is to ensure that the `build` and `dist` directories exist.

These values may differ from the names used previously only when they are supplied by the user in a build config file.

The `build` directory is used to hold intermediate files used by the build system in order to setup the behavior for final building and usage by other tools such as our own running system.

Any setup in order to facilitate running the behavior is done here.

The `dist` directory is where the built, bundled, behaviors are placed alongside their metadata if configured to do so.


# Collection
