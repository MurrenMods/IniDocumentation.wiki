# GIMI Ini File Documentation

## Preface
This is a GIMI-based ini file documentation. This is the first version, so only the most basic syntax is covered. Some programming language knowledge may be required. But don't worry, we will update it in the future, the ultimate goal is to make `.ini` files easy to understand. <br>
This wiki was originally written in chinese; Later it has been translated and revised by a non-english native and then reworked by a non-english person, so some translation errors may have occured.
<br><br><hr>

## Notice

This documentation was written for GIMI specifically; Some syntax may not apply to 3DMigoto. Most syntax will not apply in standard `.ini` files. <br>
It is recommended to turn on file extensions in your explorer view. <br>
It is also recommended to use the development version of GIMI; This is still a full release, but it will show errors on mods, which is useful to troubleshoot mistakes in your `.ini`s.
<br><br><hr><hr>

## Overview

### What Are `.ini` Files?

Generally, `.ini` files are config dictionary-style files; They are used in computers to store configuration and similar static information, in a key-value pair style. Many variants exist, usually depending on what program reads them. In the case of GIMI, a syntax applies that you need to know to understand the files; Read it in [[the Syntax chapter|O1. Syntax]]. You've probably seen the files before, in the mod folders.<br>
As long as you know how to distinguish between sections and parameters, and how to write comments, you should be good. If you're interested, you can check the [Wikipedia page](https://en.wikipedia.org/wiki/INI_file) for more information on `.ini` files in general.
Lastly, it's worth mentioning that while normal INI files are case-insensitive, in GIS the section names follow the PascalCase convention.
<br><br><hr>

### Sections
Because each section has their own parameters and designed contents, we will discuss them each in their own chapter:<br>
[[Constants|S1. Constants]]<br>
[[Present|S2. Present]]<br>
[[Key|S3. Key]]<br>
[[Overrides|S4. Overrides]]<br>
[[Command Lists|S5. Command Lists]]<br>
[[Custom Shaders|S6. Custom Shaders]]<br>
[[Resources|S7. Resources]]<br>


### Other Information
Other relevant information can be found in these chapters:<br>
[[Syntax|O1. Syntax]]
[[Variables|O2. Variables]]<br>
[[Operators|O3. Operators]]<br>
[[Ini Parameters|O4. Ini Parameters]]<br>