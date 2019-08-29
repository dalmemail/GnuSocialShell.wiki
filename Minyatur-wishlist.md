# GnuSocialShell v2.0 Minyatur (wishlist)

## What is Minyatur?

Minyatur is the codename of GnuSocialShell v2.0, a new release of GnuSocialShell that I'll release this summer. Development will start in June, and until that you can submit your suggestions for new features.
### How can I submit a new feature?
* Email me (dalmemail AT amaya _dot_ tk) with your comments and suggestions
* Leave me a status in the GnuSocial network (to @gnusocialshell@quitter.se or @liberadalinux@quitter.se)
* Open a new issue in this repository talking about the feature you would like to have

## Wishlist
This is the list of the features that will be added to Minyatur:

1. Use [libgnusocial](https://github.com/bashrc/libgnusocial) instead of our own lib (libgnusocial is made using the code of GnuSocialShell-lib)
2. Add --debug option; for debugging
3. Add --no-config option; for avoiding the configuration files
4. Add support for a "rc" file (instead of the actual config)
5. Add --user option; for setting the username
6. Support both "@username" and "username" strings as valid usernames
7. Add --password option; for setting the password
8. Add --ask-password option; for setting the password from a prompt (hide from screen)
9. Add --use-askpass option (from GNU wget2); for allowing the user to select an application (like ssh-askpass) which hides the password from the command line and the ps output
10. Add --protocol option; for setting the protocol (https by default)
11. Add --server/--instance option; for setting the GNU Social server where the account is
12. Add --config option; Select a custom gnusocialshell.rc file
13. Add --check-credentials/--no-check-credentials option; Set at "on" by default. Allows you to avoid checking credentials
14. Add e.g. --hide-client-name to hide the client name while posting status to the network
15. Add e.g. --proxy to use a proxy on cURL connections to GNUsocial server API
16. Add e.g. --show-status=number to set the number of status to be printed before asking for loading more. "0" here means ALL.
17. Add image displaying (using a external tool like w3mimagedisplay from the package w3m-img)
18. Add documentation (Install, Configure, Options, ...)
19. Direct messages support
20. Encryption for direct messages support
21. Add OAuth validation support
22. Add support to follow & unfollow remote users
23. Add --force-https=opt command line option. It works like in GNU Wget2: opt can be none, soft or hard. With hard only HTTPS conections are enabled, with soft GnuSocialShell will fallback to HTTP if HTTPS fails and with none GnuSocialShell will use the protocol defined with --protocol
24. A CLI-option to disable interactive mode and pass a list of commands to be executed