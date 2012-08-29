## Work in Progress

* support [piuparts](http://wiki.debian.org/piuparts/) [will be released soon]

## What would be nice to get

* sbuild / schroot support (as alternative to cowbuilder)
  * http://wiki.debian.org/SetupBuildServiceForWanna-build
  * https://www.mirbsd.org/cvs.cgi/contrib/hosted/tg/deb/pbuilderrc?rev=HEAD
* support setting custom pbuilder options
* provide further example jobs in automated deployment scripts
  * provide test suite to verify results in automated fashion
* bzr support (generate-bzr-snapshot)
* provide generic "retrieve upstream/orig sources" support
  * debcheckout
  * https://github.com/dimitri/apt.postgresql.org/blob/master/jenkins/generate-pgapt-source
* documentation for multi-distribution scenarios
  * http://pbuilder.alioth.debian.org/#ENVVARDISTRIBUTIONSWITCH
* support [fpm](https://github.com/jordansissel/fpm/) for projects without _debian/_
* dput-like support through [Promoted Plugins](https://wiki.jenkins-ci.org/display/JENKINS/Promoted+Builds+Plugin) + according upload jobs
* document the way debian/changelog is handled for snapshot vs. release builds
* support building RPMs
* support [autopkgtest](http://packages.debian.org/sid/autopkgtest)
* support [dpu-test-framework](http://anonscm.debian.org/gitweb/?p=collab-maint/dpu-test-framework.git)
* support eatmydata
* provide way to get rid of (slow) man-db

## Projects worth investigating

* https://jenkins.qa.ubuntu.com/
  * bzr branch lp:~ubuntu-server-ec2-testing-dev/+junk/ec2-automated-tests
  * bzr branch lp:auto-upgrade-testing
  * bzr branch lp:~mvo/ubuntu-jeos/mvo
  * bzr branch lp:ubuntu-server-iso-testing
* https://tails.boum.org/todo/automated_builds_and_tests/cucumber/
  * git clone git://git.immerda.ch/amnesia.git
* http://www.os-autoinst.org/
* http://autotest.github.com/