Modules missing native dependencies: https://gist.github.com/Altai-man/64a8523aa256bf35a297f9246a1e949a

Things to do:
* Automate the updating of a markdown style wiki page with the state of failing modules
 * It might end up here once it's finalized https://github.com/perl6/ecosystem/wiki/State-of-modules-on-nom
* Find some way to keep track of Issues. Issues can be accessed using Github API, but we need some way to identify the modules, maybe by adding something to the title?


Proof of concept:
* https://github.com/samcv/rakudo-appimage-module-test-automation/blob/master/failingmods.p6
* Gets failing modules from hack.perl6.org's json and processes it into a list. Eventually need to find a way to have it update the markdown file with issues we have opened relating to the module's failing
 * What the output currently looks like for that script: https://gist.github.com/samcv/5339208c44a4d65f5165508e02dd0cee

