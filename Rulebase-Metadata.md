# Rulebase Metadata
## Parser Metadata
All parsers should include additional information, non-liblognorm specific, in the comments to facilitate proper parsers compilation. Multiple entries can be specified for each metadata tag, but the behaviour might be different depending on tag. Some tags will use all the values specified and some will only respect the latest value.  
  
All metadata entries should have a form of:  
`#<whitespaces><metadata-type-specifier><metadata-tag><whitespaces><value(s)><line feed>`  
Examples:  
`# @author cybersecuritypoet`  
`#    +include network`  
## Rule Metadata
Rule metadata works similarly to parser metadata, but is specified for each rule.


## Metadata types
1. Origin metadata - information about author, creation date, etc.
2. Includes
3. Supported software versions
4. Parser ID
5. Rule metadata

### Origin Metadata
**Specifier:** `@`  
**Tags:**  
* `author` - author name
* `author-git` - link to authors git
* `date` - date when the parser was created
  
### Includes
**Specifier:** `+`  
**Tags:**  
* `include` - include a ruleset from global include folder
  
### Supported log source versions
**Specifiers:** `:`  
**Tags:**  
* `supported` - names supported version, respective to the parser version, i.e. if the parser is for major version, this will specify the minor versions supported. Can be specified multiple times
#### Special values
* `current` - The current version of the log source
* `all` - All versions of the log source
  
### Not supported log source versions
**Specifiers:** `!`  
**Tags:**  
* `supported` - as with supported, but specifies NOT supported versions
#### Special values
* `current` - The current version of the log source
* `all` - All versions of the log source
  
#### Special values
* `current` - The current version of the log source
* `all` - All versions of the log source
  
### Parser ID
**Specifier:** `#`  
**Tags:**  
* `ID` - parser ID

### Rule Metadata
#### Rule id
**Specifier:** `.`  
**Tags:**  
* `id` - rule id
