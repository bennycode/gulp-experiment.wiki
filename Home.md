## TODO
- https://angular.io/docs/ts/latest/guide/typescript-configuration.html
- http://onehungrymind.com/build-a-simple-website-with-angular-2/

Welcome to the gulp-experiment wiki!

- http://stackoverflow.com/questions/23890806/how-to-run-a-task-only-on-modified-file-with-gulp-watch
- http://stackoverflow.com/questions/24730215/gulp-newer-vs-gulp-changed
- http://stackoverflow.com/questions/28538918/pass-parameter-to-gulp-task
- https://medium.com/@pleerock/create-a-gulpfile-and-write-gulp-tasks-using-typescript-f08edebcac57#.3hytlc21r
- http://stackoverflow.com/questions/21905875/gulp-run-is-deprecated-how-do-i-compose-tasks
- http://stackoverflow.com/questions/27161903/how-to-get-task-name-inside-task-in-gulp/27535245
- https://nodejs.org/api/path.html#path_path_parse_path

## Setups

### Samples

- http://blog.der-albert.com/2015/01/08/entwicklungs-workflow-angular-typescript-und-less-mit-gulp/
- http://chariotsolutions.com/blog/post/typescript-angular2-starter-project-walkthrough-integrating-typescript/
- https://www.typescriptlang.org/docs/handbook/gulp.html
- http://stefanimhoff.de/2014/gulp-tutorial-2-development-server-browsersync-configuration/
- https://github.com/google/material-design-lite/blob/master/gulpfile.babel.js
- http://stefanimhoff.de/2014/gulp-tutorial-5-javascripts-browserify/
- https://www.sitepoint.com/transpiling-es6-modules-to-amd-commonjs-using-babel-gulp/ (**🌟**)

### Advanced

- http://drewbarontini.com/articles/building-a-better-gulpfile/
- http://engineroom.teamwork.com/10-things-to-know-about-gulp/
- http://paulsalaets.com/posts/reusable-pipelines-in-gulp-build
- https://angular.io/docs/ts/latest/guide/typescript-configuration.html
- http://blog.rangle.io/angular-gulp-bestpractices/

## Techniques

- http://stackoverflow.com/questions/29614917/getting-relative-source-destination-in-gulp-task
- http://stackoverflow.com/questions/24600052/run-code-after-gulp-task-done-with-all-files

**tsconfig.json**
- http://www.typescriptlang.org/docs/handbook/tsconfig-json.html
- http://www.typescriptlang.org/docs/handbook/compiler-options.html
- https://angular.io/docs/ts/latest/guide/typescript-configuration.html#!#tsconfig

## Notes

By default `gulp-load-plugins` will only work with NPM packages that are prefixed with `gulp-`, you can change this behaviour like so:

```javascript
var plugins = require('gulp-load-plugins')({
  pattern: '*'
});
```

## Browsersync

- https://www.browsersync.io/docs/options/

## Demo
- http://onehungrymind.com/build-a-simple-website-with-angular-2/