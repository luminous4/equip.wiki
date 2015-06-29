// Commands:

  // Primary commands -- use these!

    // grunt rebase
      // 1. runs the command 'git pull --rebase upstream development'
      // 2. 'grunt build'

    // grunt push
      // 1. 'grunt rebase' (see above)
      // 2. runs the command 'git push heroku master'
      // 3. runs the command 'git push origin'
  
    // grunt serve
      // 1. 'grunt test'
      // 2. 'grunt build'
      // 3. nodemon 
      // 4. watch for changes. 
        // a. on javascript file change, concat + uglify
        // b. on css file change, cssmin


  // Secondary commands -- ideally you should not have to use these directly

    // grunt build
      // 1. concat
      // 2. uglify
      // 3. cssmin

    // grunt test
      // 1. mocha
      // 2. jshint
