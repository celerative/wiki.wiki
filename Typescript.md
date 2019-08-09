## Useful Types
- Partial<T> makes every property of T optional


## React

### React-Router
you can specify props of components wrapped with `withRouter` by typing them as follows: `RouteComponentProps<{ queryParamName: string }>`

the component type could be `React.FC<RouteComponentProps<{ projectSlug: string }>>`

## linting
tslint will only catch some of the bugs, you should also run the typescript compiler `tsc` in CI

example in package.json:
```
"scripts": {
    "lint": "tslint --project tsconfig.json --config tslint.json 'src/**/*.ts*' && tsc -p tsconfig.json --noEmit",
},
"dependencies": {
    "typescript": "^3.4.3",
    "tslint": "^5.16.0",
}
```

#### how to configure the linter on your editor
https://github.com/Microsoft/typescript-tslint-plugin#configuration-options


## Suggestions
- Add a $TypeFixMe type (aliased to any `export type $TypeFixMe = any`) if migrating to ts an existing js project, instead of allowing implicitany or setting the `any` type. This will help you identify future migration types

## how to install missing library types
When Installing new libraries, please also install its typing definitions (if the lib does not already come with types). 95% of the time the library will have types you can install doing `npm install @types/mylibnamehere` (you can check for existence at https://microsoft.github.io/TypeSearch/)

## Additional References
- https://learnxinyminutes.com/docs/typescript/
- https://github.com/typescript-cheatsheets/react-typescript-cheatsheet
- https://github.com/piotrwitek/react-redux-typescript-guide

