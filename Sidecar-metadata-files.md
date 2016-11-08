For each .pdf file found in the input, there should be a corresponding sidecar file containing the appropriate metadata for that pdf. The sidecar file name should match the PDF's filename, but with a `.meta` extension instead of the `.pdf` extension.

### .meta file syntax
Sample contents of a `.meta` file should be `key: value` pairs.

#### `key` can be one of:

* name
* policy number
* old policy number
* employee types
* author
* date created
* date updated

#### `value` can be:

* one or more words
* a date in mm/dd/yyyy format
* comma separated values



### Example:
There exists a pdf called `Attendance Management.pdf`, and the sidecar file for this file should be named `Attendance Management.meta`, with contents as follows:

```
name: Attendance Management
policy number: 53
old policy number: 430
employee types: admin, operators, hr
author: Geoff Holland
date created: 1/02/1995
date updated: 7/17/1995
```