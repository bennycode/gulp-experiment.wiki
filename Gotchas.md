```javascript
...

function minifyIfNeeded() {
  return plugins.util.env.type === 'production' ? plugins.uglify() : plugins.util.noop();
}

gulp.task('compile', function() {
  return gulp.src([])
    .pipe(sass())
    .pipe(concat('styles.css'))
    .pipe(minifyIfNeeded())
    .pipe(gulp.dest('web/css'));
});
```

```bash
gulp compile --type=production
```