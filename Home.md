# Welcome to the ActiveRules documentation wiki.

ActiveRules seeks to make creating performant cloud based applications easy. It does this by moving the spec, terms and ruels to first class citizens in the code base. It's a very opinionated way to create code, if you give it a chance we think you'll like it.

## Example

We'll define a simple auth app.

### Create the terms

`ar term create noun username string`

`ar term create noun password securestring`

### Create Login ARbject

`ar arbject create login username password`

### Create ARbject Handler

`ar handler create login`

### Create Spec

`ar spec login auth auth`

### Create Environment

`ar environment create dev aws <profile> <acctid>`

### Spin up Infrastructure

`ar infrastructure create dev`

### Deploy API

`ar api deploy auth dev`

### Deploy WebSocket API

`ar ws deploy auth dev`

### Perform an Integration Test

`ar test auth dev`
