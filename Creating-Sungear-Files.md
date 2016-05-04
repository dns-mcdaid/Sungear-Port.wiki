# Creating Sungear Files

1. [Sungear Data File](#sungear-data-file)
2. [Gene/Case Definition File](#genecase-definition-file)
3. [Group Definition File](#group-definition-file)
4. [Group Hierarchy File](#group-hierarchy-file)
5. [Element to Group File](#group-to-element)
6. [GeneLights File](#genelights-file)

### General Information

There are four files that are required for Sungear to load a Sungear file. There is a file for defining the genes, the groups, how the groups are organized, and which groups will have which elements.

Comments are allowed at the beginning of each file, but not afterwards, in the from of beginning bracket and end bracket.

Example: `{ comments in here }`

Delimiters are pipes and in some instances spaces, `|` and ` `.

Files can be named with any or no extension.

### Sungear Data File

This file contains two parts, the header and the data. The header contains a list of the anchor names and a name for the elements. The anchor names will be displayed on the sungear dialog within the application. Element identification should be unique.

#### Examples

* [Gene Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/example.sun.txt)
* [Baseball Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/batting2004.txt)

### Gene/Case Definition File

This file contains element identification and any other information you wished to be displayed about the elements. The element identification should be unique and will be used by the Sungear Data File and the Elements to Groupings File.

#### Formal Definition

`ElementID | [Any Information]`

#### Examples

* [Gene Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/example.annotation.txt)
* [Baseball Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/players.txt)

### Group Definition File

This file contains group names and any other information you wish displayed about the groups.

#### Formal Definition

`GroupName | [Any Information]`

#### Examples

* [Gene Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/example.groups.txt)
* [Baseball Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/teams-annot.txt)

### Group Hierarchy File

This file contains how the groups are organized in a hierarchy. This is done by giving the group name followed by a list of groups that are underneath. This file can be blank but must be provided.

#### Formal Definition

`GroupName | [GroupName [GroupName]*]`

#### Examples

* [Gene Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/example.hier.txt)
* [Baseball Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/teams-hier.txt)

### Group to Element

This puts all elements into the appropriate group. Elements may be put into separate groups.

#### Formal Definition

`Group Name | Z Score | [Element]*`

#### Examples

* [Gene Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/example.2group.txt)
* [Baseball Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/team2player.txt)

### GeneLights

A GeneLights file has a similar format to the Sungear file. It specifies a value (e.g. log fold change in expression) for each element across a range of conditions, or `NA` if the value is unknown. Generally the conditions will be the same as the Sungear anchors, but this is not required. The GeneLights file will be automatically recognized and loaded if it has the same name as the Sungear file with the additional of a `.gl` suffix.

#### Example

* [Gene Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/example.sun.gl)