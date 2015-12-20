## Design Doc
This page documents the design decisions that were made while designing Cinchcli and will provide historical context for the project. 

### Motivation
The main motivation for the project was my trouble in identifying a good command line parsing library for Ruby. I started using OptionParser, the default library provided by Ruby. I wasn't really satisfied with it. Then I tried Docopts. It was a good effort in producing an opinionated command line parsing library. But I really didn't like the way Docopts required me to declare commands and options. I really wanted a library that took a declarative approach to CLI parsing. Since parsing CLI options is intertwined with the CLI tool you are building, I wanted something that could take the specifications of the tool that I was building and could parse any CLI input against my tool's specifications. I started wondering if I can standardize my error messages and help messages across all of my tools. After a lot of searching, I decided it was time to build that library myself and that's how Cinchcli was born. 

### History
Cinchcli was initially called simple_cli. I prototyped the first version on a project I was writing called simple_configure. Once I found the feature set satisfactory, I extracted it the CLI parsing library of simple_configure out of that project and made it its own project and called it simple_cli. The name simple_cli was supposed to indicate its roots in the simple_configure project. But I started disliking the name very much, so I renamed this project to Cinchcli. 

