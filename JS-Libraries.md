When managing package updates use [npm-upgrade](https://www.npmjs.com/package/npm-upgrade). Make sure to include reasons when ignoring packages and commit the .npm-upgrade.json file.

### External Packages (Under Review)

[Pagix](https://github.com/brunobertolini/pagix) - pagination logic including … separators (under review in Settings App)

Pagix is intended to be used for pagination logic.

[react-loading-skeleton](https://github.com/dvtng/react-loading-skeleton) - skeleton loaders, implemented in emotion (under review in Settings App + Booking Form)

Used instead of a spinner to give a better UX

[@jcoreio/poll](https://www.npmjs.com/package/@jcoreio/poll) - used for polling payment status when checking out

Not a great lib TBH…

[iMask](http://imask.js.org/) - See [this article](https://dev.to/ttoss/taming-react-forms-with-validations-and-masks-using-imask-yup-and-react-hook-form-22p) for a good breakdown of using it (under review in Settings App) 

There is a “React” wrapper, but it seems like it’s a bit finnicky to use as is with other libraries. So far it seems to be easier to just use iMask directly. (The author has also admitted to not being a react dev)

[dndkit](https://dndkit.com/) - a generic drag and drop implementation with hooks usage (under review in Settings App, replaces [react-beautiful-dnd](https://github.com/atlassian/react-beautiful-dnd#readme))

implementation MR https://gitlab.com/tablecheck/frontend/portal-apps/settings-frontend/-/merge_requests/119 

External Packages

[@apollo/client](https://www.npmjs.com/package/@apollo/client) - GraphQL connection library for react ([docs](https://www.apollographql.com/docs/react/))

[@emotion](https://emotion.sh/) - CSS-in-JS library, use version >=10

[@fortawesome/*](https://fontawesome.com/how-to-use/on-the-web/using-with/react) - Icon library and tools for rendering SVG icons

[@loadable/component](https://loadable-components.com/) - recommended pattern for code splitting at component level

[axios](https://www.npmjs.com/package/axios) - rest http client. Note for most applications it's preferred to use @ts-react-utils/axios as a drop in replacement as it has the necessary setup to work with our authentication and various other special packages. API usage is the same as normal axios.

[bugsnag-js](https://github.com/bugsnag/bugsnag-js#readme) - error logging

[chroma-js](https://gka.github.io/chroma.js/) - color conversion and manipulation

[config (AKA node-config)](http://lorenwest.github.io/node-config/) - managing separate configs for different environments

[the order of precedence for config files](https://github.com/lorenwest/node-config/wiki/Configuration-Files#file-load-order) is especially important to understand

[copy-to-clipboard](https://www.npmjs.com/package/copy-to-clipboard) - yes

[currency.js](https://currency.js.org/) - Currency formatter library, please use the definitions from Pokedex (In progress) or from [Monolith](https://gitlab.com/tablecheck/monolith/tablesolution/-/blob/develop/engines/vesper_core/config/data/currencies.yml) converted to JSON.

[dayzed](https://github.com/deseretdigital/dayzed) - calendar/datepicker library used in @tablekit/calendar component

[date-fns](http://date-fns.org/) - it’s recommended to use moment when possible due to timezone and localisation requirements in our applications. In cases where you are dealing with pure unlocalised dates then date-fns can be used with moderation when native date functions are insufficient.

[dom-to-image](https://www.npmjs.com/package/dom-to-image) - a library which can turn arbitrary DOM node into a vector (SVG) or raster (PNG or JPEG) image, written in JavaScript

[exenv](https://www.npmjs.com/package/exenv) - react render environment detection, better replacement for typeof window === undefined or similar.

[express-mung](https://www.npmjs.com/package/express-mung) - allows synchronous and asynchronous transformation of an express response.

[enum-for](https://github.com/tranvansang/enum-for) - utilities to do the equivalent of Object.keys or Object.values on an enum.

[file-saver](https://www.npmjs.com/package/file-saver) - the solution to saving files on the client-side, for web apps that generates files on the client

[fuse.js](https://fusejs.io/) - fuzzy text searching in JS

[i18next](https://www.i18next.com/) and [react-i18next](https://react.i18next.com/) - localisation/translation library

[immer](https://immerjs.github.io/immer/docs/introduction) - easy state manipulation (under review in Settings App)

Convention; Always name the “draft” parameter in immer’s produce and immer derived packages (ie xstate/immer) as either draft on ___Draft to help keep in mind that this is an immer produce draft.

Easier to read than multiple splats

supports patches so we don’t need much extra code to implement undo/redo [Example](https://codedaily.io/tutorials/74/Add-Undo-Abilities-to-any-Application-Easily-with-Immer-and-React)

[is-hotkey](https://github.com/ianstormtaylor/is-hotkey#readme) - simple use case for testing if a keyboard event matches a "hotkey" combination

[is-url](https://github.com/segmentio/is-url#readme) - writing our own regex + tests is a nuisance. This is simple usage of just that.

[js-cookie](https://github.com/js-cookie/js-cookie/tree/latest#readme) - manipulating browser cookies

[js-file-download](https://www.npmjs.com/package/js-file-download) - used for triggering browser download of AJAX received files.

[jszip](https://www.npmjs.com/package/jszip) - a library for creating, reading and editing .zip files with JavaScript

[KeyboardJS](https://github.com/RobertWHurst/KeyboardJS) - global keyboard event handler (Can also be used via useKeyboardJs from [react-use](https://www.npmjs.com/package/react-use))

[lodash](https://lodash.com/) - lots of great utilities, make sure to import the exact file not the whole of lodash. Good: import isString from 'lodash/isString';. Bad: import { isString } from 'lodash';

[memoize-one](https://github.com/alexreardon/memoize-one#readme) - very helpful for complicated functions that return objects so you don't trigger multiple react renders unnecessarily.

[moment.js](http://momentjs.com/docs/) - Date/Time manipulation

[numbro](http://numbrojs.com/) - Number formatting library (Deprecating [numeral.js](http://numeraljs.com/) for maintained fork of numbro)

[openapi-mock-express-middleware](https://www.npmjs.com/package/openapi-mock-express-middleware) - Wrapper over [json-schema-faker](https://github.com/json-schema-faker/json-schema-faker) that serves faked responses according to an openapi doc from an express server (under review in Booking Form)

[path-to-regexp](https://www.npmjs.com/package/path-to-regexp) - Turn a path string such as /user/:name into a regular expression.

[pure-react-carousel](https://github.com/express-labs/pure-react-carousel) - 100% ReactJS carousel that doesn't try to impose structure or styles

[query-string](https://github.com/sindresorhus/query-string#readme) - Parse and stringify URL query strings. There are many out there, we use this one.

[qrcode](https://www.npmjs.com/package/qrcode) - generates qr code.

[react (v16)](https://reactjs.org/) - Enough said

[react-beautiful-dnd](https://github.com/atlassian/react-beautiful-dnd#readme) - List based drag and drop. As of 2019-02-01 they are currently working on virtualized list support, an alternative library with more setup required is [react-sortable-hoc](https://github.com/clauderic/react-sortable-hoc#readme)

[react-csv](https://www.npmjs.com/package/react-csv) - Component for downloading an array of arrays as csv data

[react-composer](https://github.com/jamesplease/react-composer#readme) - Flatten chains of render prop pattern components

[react-dropzone](https://react-dropzone.js.org/) - Simple HTML5-compliant drag'n'drop zone for files built with React.js.

[react-hook-form](https://www.npmjs.com/package/react-hook-form) - hook-based form utilities

[react-json-view](https://github.com/mac-s-g/react-json-view#readme) - Great for debugging or development with JSON objects - only suitable for admin config use in production.

[react-merge-refs](https://www.npmjs.com/package/react-merge-refs) - merging refs

[react-router-dom (v4)](https://reacttraining.com/react-router/) - Route management

[react-table](https://react-table.tanstack.com/docs/overview) - Headless UI table library

[react-scrolllock](https://github.com/jossmac/react-scrolllock) - Prevent scroll on the body when mounted. This could be replaced by [useLockBodyScroll](https://github.com/streamich/react-use/blob/master/docs/useLockBodyScroll.md).

[react-spring](https://www.react-spring.io/) - bring your components to life with simple spring animation primitives

On animating to/from width: auto or height: auto values: https://github.com/react-spring/react-spring/issues/302

Make sure to use the imports 'react-spring/web.cjs' and 'react-spring/renderprops.cjs' or the export will break in IE 11 (see Browser Support on their [homepage](https://www.react-spring.io/))

[react-swipeable](http://dogfessional.github.io/react-swipeable/) - swipe detection

[re-charts](https://github.com/recharts/recharts) - Graphing library, easier to use then direct D3 and built for React

[react-use](https://www.npmjs.com/package/react-use) - collection of quite common and useful react hooks

Via useKeyboardJS - [KeyboardJS](https://github.com/RobertWHurst/KeyboardJS) global keyboard shortcuts

[react-visibility-sensor](https://www.npmjs.com/package/react-visibility-sensor) - sensor component for React that notifies you when it goes in or out of the window viewport

[react-webcam](https://github.com/mozmorris/react-webcam): webcam component for React

[react-window](https://react-window.now.sh/) - react bindings for "virtual-lists", helps alleviate render issues with extremely large scrolling lists. ([vs react-virtualized](https://github.com/bvaughn/react-window/issues/29))

[scrollto-with-animation](https://github.com/davesnx/scrollto-with-animation#readme) - it's all in the name! This could be replaced by [scrollTo with polyfill](https://codepen.io/gazpachu/pen/PoGGbBq)

[single-spa-react](https://github.com/CanopyTax/single-spa-react#readme) - system for serving multiple Single Page Applications as routes

  - WYSIWYG Rich text editor for React ([Example Implementation](https://codesandbox.io/s/focused-haze-msjf9e?file=/src/TipTapEditor.jsx))

[styled-tools](https://github.com/diegohaz/styled-tools#readme) - Utility tools for working with @emotion packages and styled props.

[trashable-react](https://github.com/hjylewis/trashable-react#readme) - helps prevent promises from trying to run setState (or other side-effects) inside components after unmounting. Essentially Promise.cancel for React components.

[ua-parser-js](https://github.com/faisalman/ua-parser-js) - parsing user agent strings

[url-parse](https://www.npmjs.com/package/url-parse) - parsing urls, replacement for the inbuilt browser URL which isn’t supported on IE, safari < 14 or node.js

[uuid](https://github.com/kelektiv/node-uuid#readme) - uuid generator, use when needed

[yup](https://github.com/jquense/yup#readme) - object schema validation library that can be used with a number of other form libraries

[yup-phone](https://www.npmjs.com/package/yup-phone) - yup phone validation wrapper over [google-libphonenumber](https://www.npmjs.com/package/google-libphonenumber)

Development Packages

[babeljs](https://babeljs.io/) - compiling ES6 code to browser compatible code

[chalk](https://github.com/chalk/chalk#readme) - sometimes you just need some colored shell output

[commitlint](https://marionebl.github.io/commitlint/#/) - linter for your commit messages, allows us to use auto changelog generation

[cordova](https://cordova.apache.org/) + [electron](https://electronjs.org/) - because we don't have time to build real native apps yet

[eslint](https://eslint.org/) - Keeping code consistent and clean

[faker](https://www.npmjs.com/package/faker) - Used for generating fake data, should only use in development or testing. If needed in production please request an API service.

[fs-extra](https://github.com/jprichardson/node-fs-extra) - enhanced node fs library for much easier usage and Async

[lerna](https://lernajs.io/) - A tool for managing JavaScript projects with multiple packages.

[logatim](https://github.com/sospedra/logatim#readme) - for when you need that extra bit of logging help

[mock-service-worker (msw)](https://mswjs.io/) - used for mocking out HTTP requests in the least intrusive format

[prettier](https://prettier.io/) - Auto code formatter for enforced code consistency

[storybook](https://storybook.js.org/) - documentation and fast development tool, see @tc-react-system/scripts for setup template to work with tablekit

[ts-morph](https://github.com/dsherret/ts-morph/tree/latest/packages/ts-morph) - TypeScript Compiler API wrapper. Provides an easier way to programmatically navigate and manipulate TypeScript and JavaScript code. Convenient way to generate ts files on-the-fly aligned with ts-config project setup

[webpack](https://www.gatsbyjs.org/) - bundling all those assets together

[why-did-you-update](https://github.com/jaredpalmer/razzle) - performance debugging utility

Test Packages

[cypress](http://cypress.io/) - used for frontend E2E and component testing (out of the box it cannot test a non-SSR express server), see @tc-react-system/scripts for setup templates

[fast-check](https://dubzzz.github.io/fast-check.github.com/) - property based testing, better code coverage for less dev effort: [api docs](https://dubzzz.github.io/fast-check/index.html#record) (also [here](https://github.com/dubzzz/fast-check/tree/main/documentation))

[jest](https://jestjs.io/) - testing library with great support for react

[MockDate](https://github.com/boblauer/MockDate) - Used for testing code reliant on relative moment or new Date()

[moxios](https://github.com/axios/moxios) - used for mocking axios requests

[nock](https://github.com/nock/nock) - used for mocking generic HTTP requests

[start-server-and-test](https://www.npmjs.com/package/start-server-and-test) - starts server, waits for URL, then runs test command; when the tests end, shuts down server

Frameworks

[razzle](https://github.com/jaredpalmer/razzle) - SSR with hot-reload

Build Tools

These are used internally inside @tc-react-system or are recommended when we need non-standard builds.

You should use and improve @tc-react-system if possible.

[rollup](http://rollupjs.org/) - simple speedy Javascript bundler

[microbundle](https://github.com/developit/microbundle) - zero-config bundler for building Javascript libraries

[jscodeshift](https://github.com/facebook/jscodeshift) - AST parser for running codemods across different js/ts files. (Used inside @tc-react-system/codemods)

CI Tools

Sometimes these dependencies are built into the docker image itself and are not included in the project’s dependency list. Scripts in CI config call these tools to further process compiled js/json files.

[preprocess](https://github.com/jsoverson/preprocess) - “string replacement” that can be used to replace “directives” such as @FOO blah with injected environment variables. Allows a single build to generate a single bundle that can be preprocessed with correct runtime variables on a deploy.

[preprocess-cli-tool](https://www.npmjs.com/package/preprocess-cli-tool) - cli wrapper (often used in CI scripts) for the preprocess package