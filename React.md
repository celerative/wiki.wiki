# typescript integration
- https://github.com/piotrwitek/react-redux-typescript-guide

# bundle optimizations:
- webpack bundle analyzer 
	- https://github.com/webpack-contrib/webpack-bundle-analyzer
- react loadable
	- https://github.com/jamiebuilds/react-loadable
- moment.js
	- https://github.com/iamkun/dayjs
	- https://github.com/date-fns/date-fns
	- new webpack.ContextReplacementPlugin(/moment[\/\\]locale$/, /es/),
- jsonwebtoken
	- la funcion decode aporta demasiado codigo al bundle
	- se puede reemplazar por jwt-decode
- lodash
	- lodash aliases en la config de webpack
	- https://github.com/lodash/lodash-webpack-plugin
- common chunks plugin
	- https://webpack.js.org/plugins/commons-chunk-plugin/
- el tree shaking no anda con libs que no esten escritas usando es modules
	- https://reactjs.org/docs/optimizing-performance.html

# Best practices
- duplicate source of truth
	- https://reactjs.org/blog/2018/06/07/you-probably-dont-need-derived-state.html

# Performance
- https://building.calibreapp.com/debugging-react-performance-with-react-16-and-chrome-devtools-c90698a522ad
- https://reactjs.org/docs/optimizing-performance.html

# Useful Libs:
- proptypes / flow / typescript
	- https://github.com/airbnb/prop-types-exact
- https://github.com/reduxjs/reselect
- https://ant.design/
- rendering
	- https://github.com/maicki/why-did-you-update
	- react devtools
- ramda
	- https://ramdajs.com/docs/
	- https://github.com/ramda/ramda/wiki/What-Function-Should-I-Use%3F
