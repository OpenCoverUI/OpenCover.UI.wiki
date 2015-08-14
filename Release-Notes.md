## Version 0.8.1

Changes made in this release:

- VS2015 support (#85)
- Allow showing uncovered classes in Coverage Results window (#92)
- Added better guidance for tools selection (#86)
- Optimization for NUnit test discovery (#81)
- FIX: compatibility issue with coverage results from latest OpenCover release (#82)
- FIX: error message when using CoverageExplorer when no tests are included in the opened solution (#75)

## Version 0.8

### VB.NET support
Projects using VB.NET for writing their unit tests will be supported.

### Visual Studio Theme support

_Dark theme:_

![Dark Theme](https://cloud.githubusercontent.com/assets/1618378/6157907/86ac3104-b245-11e4-9e36-71b7b9d18daa.png)

_Blue theme:_

![Blue theme](https://cloud.githubusercontent.com/assets/1618378/6157940/d9786ed4-b245-11e4-89dc-a6f46d7a05f5.png)

_Light theme:_

![Light theme](https://cloud.githubusercontent.com/assets/1618378/6157959/159b1d8a-b246-11e4-8c88-2ba3ef8c96ff.png)

### Visualization improvements
This version introduces a second option to visualize the code coverage:
Glyphs:
![image](https://cloud.githubusercontent.com/assets/500376/6992512/d03ab578-dad3-11e4-96f9-1da0bf8e01db.png)

The existing option to color the line was improved to use much more readable colors.
![image](https://cloud.githubusercontent.com/assets/500376/6993385/b4e04f44-daf2-11e4-9075-78425e1260f8.png)

You can choose your favourite visualization with the new option selector within the results window:

![image](https://cloud.githubusercontent.com/assets/500376/6992520/c74eca20-dad4-11e4-8430-c14722907d8b.png)


### New settings page:
Configurable paths to OpenCover and NUnit
![image](https://cloud.githubusercontent.com/assets/500376/6993388/e141c3e2-daf2-11e4-8049-1a2118f54efc.png)
#### Minor bugfixes