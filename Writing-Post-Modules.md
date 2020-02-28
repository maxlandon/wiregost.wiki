
At the moment, the only module type that is relatively easy to write is the Post module. The reasons are:
* The API for interacting with Wiregost implant sessions is well established and simple to use.

In this page, we'll see how to write a Post-Exploitation module for Wiregost:
* How to interact with connected implants and use their functionality
* How to check and use the module's options
* How to push events to console, so to have a detailed status of the module.

We'll use the first Post-Module written for Wiregost, the `MimiPenguin` module. We will follow the following process:
1) Fill the module metadata file
2) Modify the Post module template
3) Write the logic of the module

We started by copying the `post` package directory in the `modules/templates` into the appropriate path (creating the subdirectories if needed).
The package directory contains several files and directories:
* `module.go`       - The main module logic file
* `metadata.json`   - The module metadata
* `docs/`           - Any documentation for the module
* `src/`            - Any non-Go file needed by the module (scripts in any language)
* `data/`           

The fact the module is first and foremost a Go package, you can:
* Delete the directories you don't need
* Add as many directories you would need
* Add as many Go files you need.


---
## 1) Module Metadata File

The `MimiPenguin` module metadata file is seen below. Note that the file is named `metadata.json` and **MUST HAVE THIS NAME**. Otherwise,
Wiregost will not find it.

```json
{
        "type": "post",
        "name": "MimiPenguin",
        "path": ["post", "linux", "x64", "bash", "credentials", "MimiPenguin"],

        "author": ["Dan Borges (@ahhh"],
        "credits": ["Hunter Gregal (@HunterGregal)"],

        "platform": "linux",
        "arch": "x64",
        "lang": "bash",
        "privileged": true,

    "description": "mimipenguin is a bash script used to find plaintext credentials in memory during post-exploitation. Must be run as root. It automates the dumping of 
    memory and searches for Linux user credentials. The MimiPenguin script is downloaded from the C2 Server, executed and then deleted.",
        "notes": "https://attack.mitre.org/wiki/Software/S0179",

        "options": {
                "Session": {"name": "Session", "value": "", "required": true, "flag": "", "description":"Implant session to run this module on"},
                "TempDirectory": {"name": "TempDirectory", "value": "/tmp", "required": true, "flag": "", "description":"Directory in which to download the MimiPenguin script."}
        }

```

* `type`:           Indicates the type of module (post/payload/exploit/auxiliary)
* `name`:           Name of the module
* `path`:           An array of strings, starting with module type, giving the path to the module *package directory* (not the `module.go` file)
* `author`:         An array of strings giving the module's authors
* `credits`:        An array of strings giving credits 
* `platform`:       (IMPORTANT) The Operating System of the module's target. Will be checked against the Session, to ensure the module can be run.
* `arch`:           The CPU architecture of the target. Not really useful now, as no checks are performed against it.
* `lang`:           The language of the module/or the scripts giving its main functionality
* `privileged`:     Does the module requires root privileges ? Not really useful now, as no checks are performed
* `description`:    A description for the module. 
* `notes`:          Any additional notes/information/links useful for the module

* `options`:        Options are stored as a `map[string]*Option`. Most of the time, `string` is also the name of the option.
    - `name`        - Name of the option
    - `value`       - Default value for the option
    - `required`    - Is the option required (you should give a default value if true)
    - `flag`        - The command line flag for the option (used if a script parses the option, or if the option is command line argument). Sometimes
                      a command line flag starts with a single dash and other times with a double dash. Sometimes the flag is not descriptive enough (`-x`).
                      When it is the case, you can give a flag value that you will be able to use instead of the value, or in conjunction with it.
                      This is not always required, and in many cases not used at all.
    - `description` - A description for the option.


---
## 2) Module Template


---
## 3) Module Logic 

