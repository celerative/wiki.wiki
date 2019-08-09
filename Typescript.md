## linting
tslint will only catch some of the bugs, you should also run the typescript compiler `tsc` in CI


## Suggestions
- Add a $TypeFixMe type (aliased to any `export type $TypeFixMe = any`) if migrating to ts an existing js project, instead of allowing implicitany or setting the `any` type. This will help you identify future migration types

#### how to install missing library types
When Installing new libraries, please also install its typing definitions (if the lib does not already come with types). 95% of the time the library will have types you can install doing `npm install @types/mylibnamehere` (you can check for existence at https://microsoft.github.io/TypeSearch/)

#### how to configure the linter on your editor
https://github.com/Microsoft/typescript-tslint-plugin#configuration-options

#### Additional References
- https://learnxinyminutes.com/docs/typescript/
- https://github.com/typescript-cheatsheets/react-typescript-cheatsheet
- https://github.com/piotrwitek/react-redux-typescript-guide

