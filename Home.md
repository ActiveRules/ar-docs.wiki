# Welcome to the ActiveRules documentation wiki.

ActiveRules seeks to make creating performant cloud based applications easy. It does this by moving the spec, terms and ruels to first class citizens in the code base. It's a very opinionated way to create code, if you give it a chance we think you'll like it.

## Example

We'll define a simple auth app.

### Create the terms

`ar term noun username string`

`ar term noun password securestring`

### Create Login ARbject

`ar arbject login username password`

### Create ARbject Handler

`ar handler login`

### Create Spec

`ar spec login auth auth`

### Create Environment

`ar environment create dev aws <profile> <acctid>`

### Spin up Infrastructure

`ar infrastructure create dev`

### Deploy API

`ar api deploy login dev`

### Deploy WebSocket API

`ar ws deploy login dev`

### Perform an Integration Test

`ar test login dev`
