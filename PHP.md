apt-get install software-properties-common
add-apt-repository ppa:ondrej/php -y
apt update && apt-get install php7.4-{cli,common,fpm,curl,zip,gd,mysql,xml,mbstring,intl,apcu,gd,redis,memcached,bcmath,readline,opcache,dev,odbc} pkg-php-tools
update-alternatives --config php


curl -sS https://getcomposer.org/installer -o /tmp/composer-setup.php
HASH=`curl -sS https://composer.github.io/installer.sig`
php -r "if (hash_file('SHA384', '/tmp/composer-setup.php') === '$HASH') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php /tmp/composer-setup.php --install-dir=/usr/local/bin --filename=composer

systemctl enable php7.4-fpm

vim /etc/php/7.4/fpm/php.ini
disable_functions = pcntl_alarm,pcntl_fork,pcntl_waitpid,pcntl_wait,pcntl_wifexited,pcntl_wifstopped,pcntl_wifsignaled,pcntl_wifcontinued,pcntl_wexitstatus,pcntl_wtermsig,pcntl_wstopsig,pcntl_signal,pcntl_signal_get_handler,pcntl_signal_dispatch,pcntl_get_last_error,pcntl_strerror,pcntl_sigprocmask,pcntl_sigwaitinfo,pcntl_sigtimedwait,pcntl_exec,pcntl_getpriority,pcntl_setpriority,pcntl_async_signals,pcntl_unshare,

expose_php = Off
max_execution_time = 300
max_input_time = 180
memory_limit = 1024M
post_max_size = 30M
upload_max_filesize = 30M
date.timezone = "Europe/Bucharest"

vim /etc/php/7.4/fpm/pool.d/www.conf
vim /etc/nginx/conf.d/phpfpm74.conf
