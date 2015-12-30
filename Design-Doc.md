This page documents the design decisions that were made while designing Cinchcli and will provide historical context for the project. 

### Idea
The main idea behind this project is to provide developers a joyful way to develop CLI tools that follow standard UNIX conventions. I have built quite a few CLI tools for my own personal projects. But what I realized is that it is really hard to build consistent CLI tools that follow standard UNIX conventions and offer a great experience to the users. So I decided to dedicate a little bit of my time solving this problem. I identified the main culprit which causes most of the problems in building CLI tools. The culprit is the CLI parsing library. The motivation section documents my troubles with the currently available CLI parsing libraries. 

### Motivation
The main motivation for the project was my trouble in identifying a good command line parsing library for Ruby. I started using OptionParser, the default library provided by Ruby. I wasn't really satisfied with it. Then I tried Docopts. It was a good effort in producing an opinionated command line parsing library. But I really didn't like the way Docopts required me to declare commands and options. I really wanted a library that took a declarative approach to CLI parsing. Since parsing CLI options is intertwined with the CLI tool you are building, I wanted something that could take the specifications of the tool that I was building and could parse any CLI input against my tool's specifications. I also started wondering if I can standardize my error messages and help messages across all of my tools. After a lot of searching, I decided it was time to build that library myself and that's how Cinchcli was born. 

### History
Cinchcli was initially called simple_cli. I prototyped the first version on a project I was writing called simple_configure. Once I found the feature set satisfactory, I extracted it the CLI parsing library of simple_configure out of that project and made it its own project and called it simple_cli. The name simple_cli was supposed to indicate its roots in the simple_configure project. But I started disliking the name very much, so I renamed this project to Cinchcli.

### Feature Set
The following are the features that I wanted to have in this new CLI parsing library

* Automatically generated tool help message
* Automatically generated help messages for every command
* Automatic type checking for each CLI input
* Automatically generated error messages for each invalid CLI input
* Default values for CLI commands
* Fuzzy search for possibly misspelled commands
* Automatic tab autocompletion support for commands 

### Architecture
The fundamental requirement for Cinchcli library is the specification of the tool that you want to create. Using this specification, the library can provide all of the features listed above. But how can a developer provide this specification to the library? I chose the JSON file format for the specification. The main reason for choosing JSON is that it is a language agnostic file format. Separating out the tool specification from your actual implementation provides good separation of concerns. You can easily change your implementation with out worrying about whether or not you have broken the parsing code. Once the tool specifications are provided to the library, then the library parses the specifications and if the parsing is successful, then the specifications are used to produce help messages, error messages and validate any input provided to the CLI tool. The output of the Cinchcli library is a hash which provides a hash of attributes for each command. Your CLI tool code can take this hash as input and do its magic! 

In the following sections, I have provided details on the **Tool Specifications**, **Help Message Format**, **Error Message Format** and **Cinchcli Errors**. Please read through them carefully to understand the library code as it is implemented based on this design doc. 

### Tool Specification
As mentioned previously, the tool specification needs to be provided as a JSON file. This section specifies the list of keys that can be present in the tool specification and describes their purpose.  

* **name** (type: String, required: true) - Name of your tool. Shown in help and error messages. Spaces in the front and rear of the string are automatically truncated and the String is converted to lower case automatically. 
* **description** (type: String/type: Array, required: true) - Description of your tool. Shown in help message. Also supports multi line descriptions through the use of JSON arrays of strings. If you use an array of Strings, all the strings will be appended together to form a single large String. No new line characters will be added. So provide your own new line characters if you want the output to span several lines. 
* **version** (type: String, required: true) - Version of the CLI tool that is currently installed. Version field uses a String type instead of the float type available in JSON for flexibility. You cannot specify version numbers like "0.11.1" using float data type. That's why the String type is used. Since version strings can include beta, rc, alpha and other complex patterns, the contents of the version strings are not checked for correctness. So please make sure that you are providing the correct version string as Cinchcli will show the user what you have in the JSON file. 
* **default_help_messages_on** (type: Boolean, default: true, required: false) - By default Cinchcli handles help messages for you. But if you want to handle the help messages yourself, please force this field to false. This means that you need to manually register *--help*,*-h* and *help* commands in your JSON file and implement those commands in your Ruby code. 
* **default_version_messages_on** (type: Boolean, default: true, required: false) - By default Cinchcli handles version messages for you. But if you want to handle the version messages yourself, please force this field to false. This means that you need to manually register *--version*,*-v* and *version* commands in your JSON file and implement those commands in your Ruby code. 
* **commands** (type: Array, required: false) - You need to specify all of your CLI tool's commands as a JSON object inside this array. No empty JSON objects are allowed inside the commands array. Each object inside the array can contain the following fields
    1. **short-option** (type: String) - Short Option commands are Cinchcli's way of expressing single hyphen options. You don't have to specify the single hyphen. It will be automatically added. For example, you want "-l" as an option, then you would specify `"short-option": "l"`. Short Option commands have to be of length 1. 
    2. **long-option** (type: String) - Long Option commands are Cinchcli's way of expressing two hyphen options. You don't have to specify the two hyphens. It will be automatically added. For example, you want "--logical" as an option, then you would specify `"long-option": "logical"`. Long Option commands can be of any length. But I recommend you choose a length < 10. 
    3. **plain** (type: String) - Plain commands are commands that are not used as options. For example, you want to have a command `test` in your tool, then you will specify `"plain": "test"`. 
    4. **global_command** (type: Boolean) - If an user runs just the name of your CLI tool, a help message will be shown. If you don't want that behavior and you have an use case for the global command, please force this to be true. 
    4. You need to specify **at least one** of the above fields. You can specify all of them in a command object. But not all of them are required. **Each short-option, long-option and plain field values must be unique**. If you use **global_command**, then no other fields (short-option, long-option and plain) must be specified. 
    5. **description** (type: String/Array, required: true) - All commands are required to have a description of the command. This will be used in the command specific help message. Similar to the tool description message, this can be specified either as a String or an Array of Strings. 
    5. **alias** (type: Array, required: false) - If you have specified a **plain** command, then you have the option of using aliases. You can specify an Array of Strings as aliases. If anyone of those aliases are specified, Cinchcli will automatically set the plain alias to true and capture arguments if any. All aliased commands shouldn't contain any spaces between them.  
    

### Help Message
There are two kinds of help messages that are produced by Cinchcli library. They are

* Overall Help Message
* Command Specific Help Message

These two types of help messages take a different format. I have explained their differences in the next two subsections. Both types have been heavily inspired by awesome help messages in git, docker, etc. 

#### Overall Help Message
The Overall Help Message takes the following form. I want everyone who is reading this doc to keep in mind that format is still undergoing changes. So the format might change in future releases. 

```
usage: {name}

{description}
```

#### Command Specific Help Message

### Error Messages
Cinchcli automatically produces error messages on wide variety of circumstances. The following circumstances are automatically handled for you. 

* If no commands have been specified and global argument capture has not been enabled. 

#### Error Message Format
All CLI tools using the Cinchcli library have the exact same error messages. Cinchcli also throws in automatic fuzzy search based misspelling suggestions for users in each error message. 

The format of the error message for a specific invalid command is 

```
{name}: {command} is not a {name} command. See '{name} --help'.

Did you mean one of these?
        {suggested_command}
        {suggested_command2}
                ...
                ...
                ...
                ...
```
### Cinchcli Errors
This library is written in Ruby, a dynamically typed language. I have done my best to manually check the types of your input JSON specifications file. This section specifies the list of errors that you as a developer of the tool might run into while developing your tool based on the errors in your specifications.

* **JSONFileNameNullError** - A null JSON file name provided
* **JSONFileNameNotStringError** - A non String JSON file name provided
* **JSONFileNameEmptyError** - An empty String has been provided for the JSON file name
* **JSONFileNonExistantError** - A non existent path to JSON file provided
* **InAccessibleJSONFileError** - An inaccessible JSON file provided or the file is corrupted
* **UnParsableJSONFileError** - A unparsable JSON file provided
* **NullARGVError** - A null ARGV provided as input to CinchCliBuilder constructor
* **EmptyJSONSpecsFileError** - A valid but empty JSON file has been provided as the specifications for the CinchCliBuilder constructor. 
* **NoNameFieldInJSONSpecsFileError** - Required name field missing in the JSON specifications file
* **NameFieldInJSONSpecsFileNotStringError** - A non String type has been specified for the name field
* **NameFieldInJSONSpecsFileHasEmptyStringError** - An empty String specified for the name field
* **NameFieldInJSONSpecsFileHasSpacesInBetweenError** - The String specified for the name field is either made up of multiple words or there is a space in between. 
* **NoDescriptionFieldInJSONSpecsFileError** - Required description field missing in the JSON specifications file
* **DescriptionFieldInJSONSpecsFileNotStringOrArrayOfStringsError** - The value specified for the description field contains a non String or non Array of Strings as the value.
* **DescriptionFieldInJSONSpecsFileHasEmptyStringError** -  An empty String specified for the description field
* **DescriptionFieldInJSONSpecsFileHasEmptyArrayError** - An empty Array specified for the description field
* **DescriptionFieldInJSONSpecsFileHasArrayWithNonStringElementsError** - An array with non String elements have been provided for the description field. 
* **NoVersionFieldInJSONSpecsFileError** - Required version field missing in the JSON specifications file
* **VersionFieldInJSONSpecsFileNotStringError** - A non String type has been specified for the version field
* **VersionFieldInJSONSpecsFileHasEmptyStringError** - An empty String specified for the version field
* **DefaultHelpMessagesOnFieldInJSONSpecsFileHasNonBooleanValueError** - A non Boolean value has been specified for the default_help_messages_on field. 
* **DefaultVersionMessagesOnFieldInJSONSpecsFileHasNonBooleanValueError** - A non Boolean value has been specified for the default_version_messages_on field. 
* **CommandsFieldInJSONSpecsFileHasNonArrayValueError** - A non array value has been specified for the commands field. 

### Porting
Even though this library is implemented in Ruby, there is nothing preventing it from being ported to other languages. The only requirement is that the language you are trying to port to must have a JSON parsing library. I am currently working on a port to Node.js based on this design doc. You can follow the progress on https://github.com/adhithyan15/cinchcli-node