If you would like to use [supervisord](http://supervisord.org/) to start Cardinal, monitor logs, and ensure that it is restarted if it crashes, you may use the `supervisord.conf` file provided in the `etc/` directory.

Move the file into your supervisord configuration directory. For example on Debian, you could place it at `/etc/supervisor/conf.d/cardinal.conf`.