# Pipeline
Creating a bundle consists of sequentially executing modules.


# SPEC file
The input data for a mac package is an XML file that describes the parameters for creating the package, as well as instructions for each of the steps to be executed. This file is called the **SPEC**.
An bundle build consists of one or more **modules**. The modules are executed in the order in the file.
A module  is composed of one or more **steps** in an ordered list.



## Basic properties

Each SPEC file should specify basic information about the application that is to be built. These properties are typically specified at the beginning of the file.

#### app-name
  - type: string  
  - required: YES  
  - A string defining the application id. This property is used as the bundle basename

#### certificate-id
  - type: string  
  - required: NO  
  - An Apple developer ID. If this property is set macpack will sign the bundle.




| Parametert | Type   | Required | Comments |
|------------|--------|----------|----------|
| app-name   | string |  Yes     | A string defining the application id. This property is used as the bundle basename |
| certificate-id| string | No    |An Apple developer ID. If this property is set macpack will sign the bundle. |




#### Example
```yaml
---
app-name: Flacon
version: 7.0.1
certificate-id: "Developer ID Application: Alex Sokolov (DEADBEEF012)"

```

## Modules

The module list specifies each of the modules that are to be built as part of the build process. One of these modules is the application itself, and other modules are dependencies and libraries that are bundled as part of the bundle. While simple applications may only specify one module, and therefore have short modules sections, some applications can bundle numerous modules and therefore have lengthy modules sections.

Each **module** executes part of the overall process, running one or more **steps**.


#### Example
```yaml
...
modules:
  - name: Flacon
    steps:
        
      - command:
          - cmake
          - -DCMAKE_OSX_DEPLOYMENT_TARGET='10.10.1'
          - -Bbuild
          - src

      - command:
        - make
        - --jobs=8
        - --directory=build

    results:
        -
          destination: Contents/MacOs
          sources:
            - build/Flacon

```


## Steps
A module is composed of one or more **steps** in an ordered list. 
~~There are several types of steps.~~ Now there is only one type of step - the **command**.

## Command step

#### Example
```yaml
  steps:
      - command: mkdir -p build

      - command:
          - cmake
          - -DCMAKE_OSX_DEPLOYMENT_TARGET='10.10.1'
          - -Bbuild
          - src

      - command: [make, --jobs=8, --directory=build]

      - command: |
          cmake
          -DCMAKE_INSTALL_PREFIX=./binOnlyoffice
          -DCMAKE_OSX_DEPLOYMENT_TARGET='10.10.1'
          -Bbuild
          src
```

## Results

### Properties

 * source
   type: string

 * sources
   type array of string

 * destination
   type: string

 * permission
   type: int

 * rename
   type: string

 * skip-dirs:
   type: bool

