# Koseven

olab3 uses the kohana framework (a fork of the once great codeigniter) which was discontinued in 2016.
Fortunately there is a PHP7 compatible port of the framework called Koseven. 
So migration seemed pretty straight forward: copy koseven over kohana, see what needs to be adapted

some traps are to be noted, namely
* need to add a url config, see https://docs.koseven.ga/guide/kohana/install
* in bootstrap.php use `spl_autoload_register(array('Kohana', 'auto_load')); 
spl_autoload_register(array('Kohana', 'auto_load_lowercase')); `
* in applicaton folder replace every instance of `Request::current()->redirect($target);` with `Controller::redirect($target)`
* in application/classes/controller/base.php the redirect to start page is broken because class names in koseven are uppercase now. It took a while to hunt this down, to resolve a chose to rewrite line 362 to:`if (strtolower($this->request->controller()) == 'home' AND strtolower($this->request->action()) == 'index') {` but 
`if ($this->request->controller() == 'Home' AND $this->request->action() == 'index') {` should work just as well

after those steps I was able to log in with olab. 

