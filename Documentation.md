## Documentation
[Sphinx](http://sphinx-doc.org) documentation is available for all classes/functions.  There is a Makefile in the docs directory.

### High-level Overview
#### client
client.py contains the main logic in the client. It's main method is obtain_certificate.  For usage information, checkout [letsencrypt/scripts/main.py](https://github.com/letsencrypt/lets-encrypt-preview/blob/master/letsencrypt/scripts/main.py#L122)

The most confusing aspect about client.py is the separation of Authenticator (self.auth) and Installer (self.installer).  They serve two separate purposes, but they may be an instance of the same class that can perform both functions.  More info in the next section.

#### Authenticators/Installers
Defined in letsencrypt/client/interfaces.py

**Authenticator Interface** - classes that can perform the domain validation challenges of the [ACME Spec](https://github.com/letsencrypt/acme-spec)

When you implement the Authenticator interface, the client expects that you can take in a list of Domain Validation challenges (named-tuples currently defined in challenge_util), and return a list of responses suitable for an AuthorizationRequest message (ACME dict response).

If the Authenticator is incapable of solving all of the given challenges at once, it may return a None response for the challenge in its list of responses.  The client will attempt to achieve as many Authorizations as possible and will return with the updated list of outstanding challenges with a new call to perform(chall_list).

Once an Authorization is received for a name. The Authenticator is notified with a list of the associated challenges via the cleanup(chall_list) call.  This allows the Authenticator to revert any configuration changes it may have made for the challenge or any other "cleanup" activity.

The Authenticator specifies its capabilities and preferences through the get_chall_pref(domain) function.  Different Authenticators may have different capabilities, and client.py will take these into account when assigning challenges.  Not including a challenge in the list implies that the Authenticator is incapable of performing the challenge.

**Installer Interface** - meant to represent any service that could use a TLS certificate.  If you would like to create a service that automatically installs a LetsEncrypt certificate using this client.  You should implement this interface.  We plan on revamping this shortly to provide a better, more general, API (remove idea of vhost and replace it with domain, change enable_* to something more general).  It should be possible to use the [Stand-alone Authenticator](https://github.com/letsencrypt/lets-encrypt-preview/issues/63) with any installer which should simplify the task considerably.

##### Apache - Authenticator and Installer
**ApacheConfigurator** - class that implements both the Authenticator and Installer interfaces. Uses the AugeasConfigurator as a base class.

**AugeasConfigurator** (augeas_configurator.py) - Intended to be further subclassed, this class contains all of the methods and variables for saving and reverting configuration changes that are made with the open source project [Augeas](http://augeas.net/).  Essentially, configurator's that use Augeas can reuse all of this "save" infrastructure that is designed to be "ACID" compliant.  If the save transaction isn't executed completely, the save state will be reverted the next time the program starts, which is essential for avoiding misconfigurations.  More on the current "save" infrastructure below.

#### Display
Tries to separate out all output logic through the use of a "display" object.  This allows classes like the Client to simply say display.generic_menu(...) and the output will be formatted correctly depending on whether the user wanted the "text mode", "dialog mode"... or other modes in the future.

#### Utility Functions
There are several files that contain utility functions, le_util.py, crypto_util.py, challenge_util.py.
le_util.py (le = lets encrypt) functions are generic and meant to be useful throughout the project.
crypto_util.py contains cryptographic functions.

#### Schematas
acme.py and the schematas are meant to validate the protocol messages.  They confirm that all fields in all messages are appropriate which should aid in testing, debugging and the security of the project.  Messages are verified in both the outbound and inbound directions.

### Configuration and Saving with Augeas

All current configuration changes (Apache) are handled by Augeas which uses
a subset of XPath to find changes.  This is mostly handled in augeas_configurator.py and the apache.parser currently.  The Augeas Configurator should be capable of being extended for other types of configuration files.  See [Augeas](augeas.net) for more information.

#### Saving/Restoring Files
augeas_configurator.py has been designed such that the
program can fail or shutdown at anytime and be restarted back into a useful
and clean configuration state.
In general, there are two types of saves, TEMPORARY and PERMANENT.
*TEMPORARY saves are used for challenges.  These are configuration changes
that should not be checkpointed. The user cannot rollback to one of these
states.
*PERMANENT saves are basically any changes that are not for performing challenges.

Mutual Exclusion: If there is a TEMPORARY save ongoing, you may not make any
permanent saves. Likewise, if you are in the process of creating a PERMANENT
CHECKPOINT, you can not create a TEMPORARY save.

Before any save (any configuration change), all associated changed files are
added to temporary directories. These temporary directories contain a list of
all newly created files, all of the files before they were changed, and
human-readable notes describing the changes.

Once a PERMANENT save is ready to be turned into a checkpoint, it is given
a "title" and all files from the IN_PROGRESS save directory are moved to a
permanent time-stamped directory.

Save directories contain all of the information necessary to rollback changes,
and are created before any actual change to the configuration takes place.

Upon AugeasConfigurators startup, the system should check to see if there were any
IN_PROGRESS or TEMPORARY saves and will immediately roll them back,
placing the client in a stable, checkpointed state.

Some finesse is required to use this system appropriately.
Here are the main points.

1. Before creating files you must specify their paths to the Configurator.

2. self.save_notes are expected to be included for changes. These are
human-readable notes which can be read with --view-checkpoints

3. Removing user files is dangerous and is not currently supported.
If this feature is desired in the future, the save infrastructure will have to
be updated to support it in a similar manner to adding files.

There are plenty of examples throughout the code.
Normal Augeas configuration changes do not modify files until all of the
changes are saved.
The main function is Configurator.save(title=None, temporary=False)

## Style Guide

Please follow this [style guide](https://google-styleguide.googlecode.com/svn/trunk/pyguide.html)

We are using [Sphinx](http://sphinx-doc.org/) for documentation.  Please try to follow the general structure already found in the code. Client.py provides a few good examples of this.

Thanks to @kuba for establishing the guidelines.

####Tools

PEP 8 style. [pep8.py](https://pypi.python.org/pypi/pep8).  Please use the latest version from pip.

Static analyzer for Python required by style guide. [Pylint](http://www.pylint.org/)

## Notes on Security

Threat Model: Attackers can have user level access to the filesystem (perhaps from an unpatched vulnerability in the existing webserver).  The attacker should not be able to receive a trusted certificate or exploit the Let's Encrypt client via a privilege escalation attack.

The security and safety of this code is extremely important.  The program runs with root privileges and its goal is to display authoritative ownership of the service.  As with securing any program, all inputs must be carefully scrutinized.  The Let's Encrypt client attempts to guarantee all inputs are "trusted". Most of the inputs to Let's Encrypt are sensitive and many are [executed](http://olsner.se/2008/01/21/an-excursion-in-mod_rewrite/) in [one](http://httpd.apache.org/security/vulnerabilities_22.html) way or [another](http://en.wikipedia.org/wiki/Server_Side_Includes).  Therefore all inputs must be checked for root privilege in order to avoid [privilege escalation attacks](https://en.wikipedia.org/wiki/Privilege_escalation).  

le_util.py contains several helper functions to ensure a safe execution environment.  These functions are also designed to avoid [TOCTOU attacks](http://www.hpenterprisesecurity.com/vulncat/en/vulncat/cpp/file_access_race_condition.html).

The project's goal is to minimally raise the attack surface of Let's Encrypt webservers.  The code aims avoid the  introduction of any new vulnerabilities to an existing webserver.  If you find any vulnerabilities given this threat model, please raise a Github issue about it.