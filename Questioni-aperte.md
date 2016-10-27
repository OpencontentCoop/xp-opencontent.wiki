* Creare AMI Centos 7
* In cloudformation di produzione: ricordarsi di mettere solo il primo ELB in public subnet, il resto in private
* In userdata: inserire comando che faccia ping ad ansible? oppure usare [ansible tower](https://www.ansible.com/tower)?
* Gestione dei certificati: ELB non lo può fare. Quale soluzione?
   * nella macchina varnish c'è un reverse proxy (haproxy?) che gestisce il certificato -> varnish lavora in TCP?
   * https://www.digitalocean.com/community/tutorials/how-to-secure-haproxy-with-let-s-encrypt-on-ubuntu-14-04
* Gestione dei DNS: delegare una zona di ciscun comune a comunweb puntando a dns.comunweb.it?
* Gestione delle sessioni PHP:
   * https://www.digitalocean.com/community/tutorials/how-to-store-php-sessions-in-memcached-on-a-centos-vps
   * https://forums.aws.amazon.com/thread.jspa?messageID=352403
   * http://redis4you.com/articles.php?id=01
   * https://github.com/renasboy/php-redis-migrate-sessions/blob/master/php_redis_migrate_sessions
