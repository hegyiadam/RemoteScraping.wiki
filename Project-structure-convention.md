# Folders
Use the following folders with the contents described:
* Source: includes the implementation
* Tests: includes the test projects and test setting files
* Tests/Artifact: includes artifact files
* Example: if there is any usage example
* Deploy: Build result
* Deploy/TestResults: test results
* Deploy/Tests: built tests
* Deploy/<name>: built source. Do not build every source in different folders

# Project naming convention
\<**Solution name**\>.\<**Type** (Source/Test/Example)\>.\<**Project name**\>

# Tips
If possible name the project as it has to be in the project creation window.
Use Output option in Project Properties/Build tab
Use the following test.runsettings file as default:
```
<?xml version="1.0" encoding="utf-8" ?>
<RunSettings>
  <RunConfiguration>
    <ResultsDirectory>..\Deploy\Tests\TestResults</ResultsDirectory>
  </RunConfiguration>
</RunSettings>
```
To load this file open: Resharper>Options>MsTest tab
