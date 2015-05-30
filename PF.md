### Enable PF integration

```sh
sed -i.bak -e '/add_to_pf/ s/0/1/' /var/db/sentry/sentry.pl
table sentry_blacklist persist
block in quick from <sentry_blacklist>
```