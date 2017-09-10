Welcome to the pyramid-jwt wiki!
Prepare your environment of Pyramid, we work with python 3.5

* 1. > > > > > anouar99pac: sudo apt-get install python-virtualenv
* 1. > > > > > anouar99pac: mkdir -p Projects/pyramid-demo
* 1. > > > > > anouar99pac: virtualenv -p /usr/bin/python3 Projects/pyramid-demo
* 1. > > > > > 	Already using interpreter /usr/bin/python3
* 1. > > > > > 	Using base prefix '/usr'
* 1. > > > > > 	New python executable in Projects/pyramid-demo/bin/python3
* 1. > > > > > 	Also creating executable in Projects/pyramid-demo/bin/python
* 1. > > > > > 	Installing setuptools, pip...done.
* 1. > > > > > anouar99pac: cd Projects/pyramid-demo
* 1. > > > > > anouar99pac: . bin/activate

pip install pyramid 

after we can use command of pyramid to create a structure of the project :

pcreate -s alchemy PyramidDemo && echo ok

pserve developement.ini

curl -O http://127.0.0.1:8880/test-api


Or you can git clone my project :
(after you activate you env virtual in py 3.5)

pip install -e .