Flask deployment options:
http://flask.pocoo.org/docs/0.12/deploying/

I am trying out the mod_wsgi package which "provides an Apache module that implements a WSGI compliant interface for hosting Python based web applications on top of the Apache web server."

* I first activated my virtual environment
  * source VIRTUALENV/bin/activate
* I then had to install Apache. Since we're using RHEL, we use yum.
  * sudo yum install httpd
  * sudo yum install httpd-devel
* I then tried to install mod_wsgi
  * pip install mod_wsgi
* However, I got an error message saying gcc was not installed, so I installed that.
  * sudo yum install gcc
* I tried installing mod_wsgi again
  * pipi install mod_wsgi
  * Getting this error message: 

`    In file included from src/server/wsgi_convert.h:24:0,`
                     `from src/server/wsgi_convert.c:21:`
    `src/server/wsgi_python.h:24:20: fatal error: Python.h: No such file or directory`
     `#include <Python.h>`
                        `^`
    `compilation terminated.`
    `error: command 'gcc' failed with exit status 1`
  * Looked at this thread: https://github.com/GrahamDumpleton/mod_wsgi/issues/87
  * Turns out I need the development version of Python
    * sudo yum install python36-devel
  * Now I installed mod_wsgi successfully
* I'm able to start the server with a default page
  * ./VIRTUALENV/bin/mod_wsgi-express start-server
* However, I wasn't able to view it from my web browser because there were no inbound rules for port 8000 on my AWS instance. I added it as an inbound rule through the AWS console and I am now able to view it through my browser.

Resources:
* http://flask.pocoo.org/docs/0.12/deploying/mod_wsgi/
* https://github.com/GrahamDumpleton/mod_wsgi