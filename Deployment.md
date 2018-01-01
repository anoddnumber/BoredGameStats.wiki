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
* In order to run our application, we have to create a .wsgi file. According to the flask documentation, it probably only needs to have "from yourapplication import app as application" in it. I tried from web_server.web-server import app as application" but looks like dashes aren't allowed in import statements. I renamed web-server.py to web_server.
* Now I'm getting another error: 

`[Tue Dec 26 23:23:14 2017] [error] [client 216.243.38.181] mod_wsgi (pid=17461): Target WSGI script '/tmp/mod_wsgi-localhost:8000:500/handler.wsgi' cannot be loaded as Python module.`
`[Tue Dec 26 23:23:14 2017] [error] [client 216.243.38.181] mod_wsgi (pid=17461): Exception occurred processing WSGI script '/tmp/mod_wsgi-localhost:8000:500/handler.wsgi'.`
`[Tue Dec 26 23:23:14 2017] [error] [client 216.243.38.181] Traceback (most recent call last):`
`[Tue Dec 26 23:23:14 2017] [error] [client 216.243.38.181]   File "/tmp/mod_wsgi-localhost:8000:500/handler.wsgi", line 94, in <module>`
`[Tue Dec 26 23:23:14 2017] [error] [client 216.243.38.181]     recorder_directory=recorder_directory)`
`[Tue Dec 26 23:23:14 2017] [error] [client 216.243.38.181]   File "/home/ec2-user/projects/BoredGameStats/VIRTUALENV/local/lib/python3.6/site-packages/mod_wsgi/server/__init__.py", line 1400, in __init__`
`[Tue Dec 26 23:23:14 2017] [error] [client 216.243.38.181]     exec(code, self.module.__dict__)`
`[Tue Dec 26 23:23:14 2017] [error] [client 216.243.38.181]   File "/home/ec2-user/projects/BoredGameStats/boredgames.wsgi", line 1, in <module>`
`[Tue Dec 26 23:23:14 2017] [error] [client 216.243.38.181]     from web_server.web_server import app as application`
`[Tue Dec 26 23:23:14 2017] [error] [client 216.243.38.181]   File "/home/ec2-user/projects/BoredGameStats/src/web_server/web_server.py", line 2, in <module>`
`[Tue Dec 26 23:23:14 2017] [error] [client 216.243.38.181]     import config`
`[Tue Dec 26 23:23:14 2017] [error] [client 216.243.38.181] ModuleNotFoundError: No module named 'config'`
  * Turns out there was a problem in the import statement in the web_server file. I fixed it and it works now.


Summary to run the web server:
* ssh into the AWS host
* git pull the latest code
* activate the virtual environment (source VIRTUALENV/bin/activate)
* run this: mod_wsgi-express start-server boredgames.wsgi & - If the web server is already running, it will tell you the process ID. Kill it with "kill {process id} and rerun the above command.

Random Notes:
* To kill the server if it is running in the foreground, run Control C.
* Note: if there are more jobs in the background, use the "jobs" command to see what they are. Use "bg" and "fg" followed by the job number to move them between the background and foreground.

Resources:
* http://flask.pocoo.org/docs/0.12/deploying/mod_wsgi/
* https://github.com/GrahamDumpleton/mod_wsgi