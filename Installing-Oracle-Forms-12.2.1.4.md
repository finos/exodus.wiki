# Configure The Servers
(Refer to the video on the youTube Channel for installing Oracle Forms 12.2.1.4)

[Jump To The Location In The YouTube Guide](https://youtu.be/y9d-ffO99Mk?t=828 "Configure Servers") 

~~~~
MKDIR C:\Oracle\Middleware\Oracle_Home\user_projects\domains\base_domain\servers\AdminServer\security
echo username=weblogic> C:\Oracle\Middleware\Oracle_Home\user_projects\domains\base_domain\servers\AdminServer\security\boot.properties
echo password=YOUR_WEBLOGIC_PASSWORD>> C:\Oracle\Middleware\Oracle_Home\user_projects\domains\base_domain\servers\AdminServer\security\boot.properties

MKDIR C:\Oracle\Middleware\Oracle_Home\user_projects\domains\base_domain\servers\WLS_FORMS\security
echo username=weblogic> C:\Oracle\Middleware\Oracle_Home\user_projects\domains\base_domain\servers\WLS_FORMS\security\boot.properties
echo password=YOUR_WEBLOGIC_PASSWORD>> C:\Oracle\Middleware\Oracle_Home\user_projects\domains\base_domain\servers\WLS_FORMS\security\boot.properties
~~~~

# Configure Forms
(Refer to the video on the youTube Channel for installing Oracle Forms 12.2.1.4)

[Jump To The Location In The YouTube Guide](https://youtu.be/y9d-ffO99Mk?t=1080 "Configure Forms") 

~~~~
<Location /forms>
SetHandler weblogic-handler 
WebLogicHost localhost
WeblogicPort 9001
</Location>
~~~~