Guide about hosting the system on your domain

1- Made a clean, unique html file that will act as homepage / themed.

2- Upload in https://search-id.org, https://instant.io or any other mirror, 
and take the ID (later referred as mythemedhomeid)

3- Webmaster of domain https://example.org go to webroot via SSH.

4- Download a copy of software (it's one file, served as static)

`curl https://search-id.org/search-id.min.html -o search-id.html`

5- Switch the option 'home' to reflect your homepage/theme

`sed -i -E 's/Id2Web\.home\=\"[^\"]+\"/Id2Web.home="mythemedhomeid"/' search-id.html`

Launch this command also to update to a new ID.

This break any dependencies with domain search-id.org.
Auto-update feature maybe schedule with crontab the previous commands.
