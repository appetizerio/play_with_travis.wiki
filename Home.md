Welcome to the play_with_travis wiki!
We collect problems w.r.t Travis environment and some useful links.

* Need modern gcc and g++
  * https://github.com/travis-ci/travis-ci/issues/6300
  * workaround: https://github.com/travis-ci/travis-ci/issues/1379
* [numpy's travis test script](https://bitbucket.org/pypy/numpy/src/master/tools/travis-test.sh?fileviewer=file-view-default)
* GLIBC>=2.1.x
  * by default, Travis provides ubuntu 12.04 (precise) with a 5-year-old libc6, definitely < 2.1.7
  * [Travis beta trusty dist](https://docs.travis-ci.com/user/trusty-ci-environment) has a 2.1.9 libc6
  * Also, heroku is using 10.04, be careful. suggestions: https://github.com/mapnik/node-mapnik/issues/228