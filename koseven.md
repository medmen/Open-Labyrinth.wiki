# Koseven

olab3 uses the kohana framework (a fork of the once great codeigniter) which was discontinued in 2016.
Fortunately there is a PHP7 compatible port of the framework called Koseven. 
So migration seemed pretty straight forward: copy koseven over kohana, see what needs to be adapted

some traps are to be noted, namely
* need to add a url config, see https://docs.koseven.ga/guide/kohana/install