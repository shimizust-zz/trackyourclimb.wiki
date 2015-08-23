1. PuTTY into server
2. Pull in code from Github repo: `git pull origin master`
3. Update php libraries if necessary: `composer update`
4. Update client-side libraries if necessary: `bower update`

### Notes

* The following are not under source control:
    * `siteproperties.ini`
    * `userimages/`
    * `bower_components/`
    * `vendor/`
* The following files are under source control:
    * `.htaccess`
    * `.gitignore`