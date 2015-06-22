### Integrating javascript frameworks

e.g to integrate angular

```Coffeescript
#Gruntfile.coffee
module.exports = (grunt) ->

  grunt.loadNpmTasks "embark-framework"

  grunt.initConfig(
    @initEmbarkConfig(
      files:
        js:
          src: [
            "app/js/angular.min.js",
            "app/js/**/*.js"
          ]
  ...
```

### Meteor

Future versions will have better support for Meteor. For now see this [workaround](Releasing-with-Meteor).