This project is extremely important for the future of the Internet, and together, we can make it a success.  There is a ton of work to be done, this list is a set of compiled issues of which we are aware.  If you would like to work on any of these sub-projects, please make an issue regarding it before you start the work. That way, everyone interested in the topic can convene and work together towards a solution in a group branch.  This list is by no means exhaustive. These ideas have just been floating around in my head for awhile, if you have ideas of your own, feel free to implement them.  All support is greatly appreciated!

When submitting pull requests, please follow the [style guide](https://github.com/letsencrypt/lets-encrypt-preview/wiki/Documentation#style-guide).

Obligatory mailing list plug - Client software development can be discussed on this [mailing list]
(https://groups.google.com/a/letsencrypt.org/forum/#!forum/client-dev)

Join our IRC channel @ freenode.net #letsencrypt

To subscribe without a Google account, send mail to
[client-dev+subscribe@letsencrypt.org]
(mailto:client-dev+subscribe@letsencrypt.org).

## Large Projects

#### NginxConfigurator

There has been alot of stated demand for nginx support and there have been a few interested developers.  It is an extremely popular webserver and it would be great if it was fully supported.  There is an Augeas lens for nginx.  There is a stub class that you are welcome to develop off of that is based on an AugeasConfigurator(). Hopefully the nginx supported lens will be sufficient.  (Augeas is also a great open source project, so we could always perfect the lens as it will help both causes.)  Of course, you are free to find your own clean solution to supporting nginx though too.  See issue #36 for more info.

#### Port to new OSes/distros

Would you like to see support in your area? We should setup a system to aid development and testing of other distributions.

## Medium to Large Sized Projects

#### NullWebserver Configurator - coming soon

## Medium Sized Projects

#### Challenge Support

Currently, the ApacheConfigurator class only fully supports DVSNI Challenges.  We still need to support the recovery mechanisms which will be handled by client.py and SimpleHTTPS.  SimpleHTTPS can be handled in the same way that DVSNI is currently/going to be handled, which is through a separate component of ApacheConfigurator.  See the branch dvsni_cleanup for an update.

None of the recovery mechanisms are supported yet (RecoveryToken, RecoveryContact).  These should be handled by the client itself.

#### Validator Class

It would be great to see all webserver configuration changes be validated.  Does the webserver deliver HTTPS at the example.com? Does HTTP traffic directed towards example.com:80 get redirected correctly to HTTPS on 443? OCSP Stapling?  We should have some Validator class that can validate the proper function of HSTS, OCSP Stapling, Redirection ect.  There is a rough outline for this in interfaces.py, but a better mechanism is probably a more general approach like validate(domain, "hsts")

#### Testing Framework

The project would benefit from building a repository of valid configurations so we can test all changes to the code against it before pushing the code into the master branch.  The ApacheConfigurator can be initialized with any SERVER_ROOT, so it should be feasible to automate the process and provide lots of tests.  This project could use the Validator class (currently a stub) to verify correct results.

If you have a configuration that you would like to guarantee works at launch and you don't mind sharing, please consider uploading your configuration to our testdata directory.

## Small Projects

#### Testing / Bug Fixes

This project hasn't been thoroughly tested yet for any system.  (See testing framework in medium projects) Do you have a strange setup that is in production? Any bug fixes to the code are always greatly appreciated. 

#### TODOs in code

There are a ton of TODOs listed in the code.  If you think you have a solution for any of them, feel free to submit a pull request.  Any help is greatly appreciated!