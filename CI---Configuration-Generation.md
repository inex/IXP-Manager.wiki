This page discusses an implemented test and was linked from our [[Continuous Integration]] page.

As IXP Manager is used to perform more and more critical automated tasks, we need to ensure that these will always work - and will especially work after code updates. This means two things:

* robust coding with sensible failure modes;
* continuous integration tests of pushed code.

This document discusses the later for configuration generation.

As per the [[Continuous Integration]] page, we have a known sample database which the CI tests use to generate configurations. We also have [known good and tested configurations](https://github.com/inex/IXP-Manager/tree/master/data/travis-ci/known-good) which the generated configurations are tested against.

Generally speaking, development on unrelated components, schema updates, etc should not affect the generation of these files and the CI ensures this by testing against the known good versions. If we are purposely updating code that will change the generated configuration, we regenerate and test the *known good* files.

## Bird Route Server Configuration Tests

Implemented [here](https://github.com/inex/IXP-Manager/blob/master/tests/apiv1/RouterControllerTest.php). These tests:

* run for two configured VLANs each on a different infrastructure;
* run for both IPv4 and IPv6;
* run for the default skin and for the `inex` skin;
* remove all comments from the configurations as these are irrelevant (and the generation time stamps the files in a comment);
* ensures the resultant configurations match the known good versions.


### Regenerating the Known Good Configurations

YMMV, but we have an automated script for this - [regenerate.sh](https://github.com/inex/IXP-Manager/blob/master/data/travis-ci/known-good/regenerate.sh) - which you can change to suit your own system.

Assuming you have enabled your [test environment](https://github.com/inex/IXP-Manager/wiki/Continuous-Integration#wiki-running-tests), you should be able to switch to the [`data/travis-ci/known-good`](https://github.com/inex/IXP-Manager/tree/master/data/travis-ci/known-good), adjust the [regenerate.sh](https://github.com/inex/IXP-Manager/blob/master/data/travis-ci/known-good/regenerate.sh) script to suit your environment and execute it.

As well as generating the configuration, it will also run `bird/bird6` to validate the configuration. Before committing, it should also be tested in a (route server test environment)[Route-Server-Testing].
