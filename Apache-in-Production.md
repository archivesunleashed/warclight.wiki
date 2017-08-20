Records may contain `/` in the Solr `id` field. Apache does not enable url encoding backslashes in urls by default. So, an item view page will result in Apache 404'ing when attempting to load item because the url is constructed with the Solr `id` field. The following is an example Apache config to enable url encoding blackslashes with Passenger.

```
<VirtualHost *:80>
  ServerName warclight.archivesunleashed.org
  LogLevel warn
  ErrorLog /var/log/apache2/warclight.archivesunleashed.org_error.log
  CustomLog /var/log/apache2/warclight.archivesunleashed.org_access.log combined

  DocumentRoot /path/to/warclightdemo/public
  RailsEnv production
  AllowEncodedSlashes on
  RewriteEngine on

  <Directory "/path/to/warclightdemo/public">
    Options FollowSymLinks
    Require all granted
    PassengerAllowEncodedSlashes On
  </Directory>
</VirtualHost>
```