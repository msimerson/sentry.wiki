## IP REPORT

    $ /var/db/sentry/sentry.pl -r --ip=24.19.45.95
       9 connections from 24.19.45.95
           and it is whitelisted

## HOME GATEWAY REPORT

    $ /var/db/sentry/sentry.pl -r
      -------- summary ---------
      1614 unique IPs have connected 76525 times
      1044 IPs are blacklisted
        18 IPs are whitelisted

## WEB SERVER REPORT

    $ /var/db/sentry/sentry.pl -r
     -------- summary ---------
     1240 unique IPs have connected 285554 times
       40 IPs are blacklisted
        4 IPs are whitelisted

## EUROPEAN DNS MIRROR

    $ /var/db/sentry/sentry.pl -r
    -------- summary ---------
    3484 unique IPs have connected 15391 times
    1127 IPs are blacklisted
       6 IPs are whitelisted
