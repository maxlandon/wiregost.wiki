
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

Because the module is first and foremost a Go package, you can:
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
* `path`:           An array of strings, starting with module type, giving the path to the module *package directory* (not the `module.go` file) (Case-sensitive)
* `author`:         An array of strings giving the module's authors
* `credits`:        An array of strings giving credits 
* `platform`:       (IMPORTANT) The Operating System of the module's target. Will be checked against the Session, to ensure the module can be run.
* `arch`:           The CPU architecture of the target. Not really useful now, as no checks are performed against it.
* `lang`:           The language of the module/or the scripts giving its main functionality
* `privileged`:     Does the module requires root privileges ? Not really useful now, as no checks are performed
* `description`:    A description for the module. 
* `notes`:          Any additional notes/information/links useful for the module

---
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

Once the module metadata file is filled, we can then modify the base Post template. Once done with these modifications, we will -almost- be able to use the module in the console.
The module template is the following, and we will modify a few things in it:

```go
package main

import (
	"github.com/maxlandon/wiregost/server/log"
	"github.com/maxlandon/wiregost/server/module"
)

// [ Base Methods ] ------------------------------------------------------------------------//

// Post - A Post Module (Change "Post")
type Post struct {
	*module.Module
}

// New - Instantiates a Post Module, loading its metadata
func New() *Post {
	mod := &Post{&module.Module{}}
	mod.Path = []string{"post", "path/to/module/directory"}
	return mod
}

var modLog = log.ServerLogger("path/to/module/directory", "module")

// [ Module Methods ] ------------------------------------------------------------------------//

// Run - Module entrypoint.
func (s *Post) Run(requestID int32, command string) (result string, err error) {

	return "Module executed", nil
}

```

* `package main`        - Replace `main` with name of you package (incidentally, the name of the package directory)
* `type Post struct`    - Replace `Post` with the name you wish, preferably the same as the module name in the metadata file. Replace all occurences of `Post`
                          with this name.
* `mod.Path = []string{"post", "path/to/module/directory"}` - Keep the `"post"` and replace `"path/to/module/directory"` with the path to your module package.
                                                             (the same as your module path in the metadata file)
* `var modLog`          - Replace the path with the same module path, for optimal logging of the module.


Once we are done with this, we can now implement the logic of the module. We will see the various functions/methods available for interacting with the implant's
session, and for providing status to the console.


---
## 3) Module Logic 

