## **NEW :** [Installing Exodus Forms](https://youtu.be/-gxjA74t57Y "Installing Exodus Forms") 

# Configure The Servers
(Refer to the video on the youTube Channel for installing Oracle Forms 12.2.1.4)

[Jump To The Location In The YouTube Guide](https://youtu.be/y9d-ffO99Mk?t=828 "Configure Servers") 

**IMPORTANT NOTE:** Copy and paste the below to an editor and change **YOUR_WEBLOGIC_PASSWORD** to whatever you set during the installation.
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

# Issues and Troubleshooting
(Refer to the video on the youTube Channel for installing Oracle Forms 12.2.1.4)

If you encounter the FRM-18122 error (Oracle Forms Debugger Failed to Initialize), or you cannot view the help documentation, you need to make sure your local environment variable (FORMS_BUILDER_CLASSPATH) matches that which is in the registry for Computer\HKEY_LOCAL_MACHINE\SOFTWARE\ORACLE\KEY_OracleHome1

For example.
~~~~
C:\Oracle\Middleware\Oracle_Home\jlib\frmbld.jar;C:\Oracle\Middleware\Oracle_Home\jlib\importer.jar;C:\Oracle\Middleware\Oracle_Home\jlib\debugger.jar;C:\Oracle\Middleware\Oracle_Home\jlib\utj.jar;C:\Oracle\Middleware\Oracle_Home\oracle_common\jlib\ewt3.jar;C:\Oracle\Middleware\Oracle_Home\oracle_common\modules\oracle.bali.share\share.jar;C:\Oracle\Middleware\Oracle_Home\jlib\dfc.jar;C:\Oracle\Middleware\Oracle_Home\oracle_common\modules\oracle.help\ohj.jar;C:\Oracle\Middleware\Oracle_Home\oracle_common\modules\oracle.help\help-share.jar;C:\Oracle\Middleware\Oracle_Home\oracle_common\modules\oracle.help\oracle_ice.jar;C:\Oracle\Middleware\Oracle_Home\oracle_common\modules\oracle.bali.jewt\jewt4.jar;C:\Oracle\Middleware\Oracle_Home\forms\java\frmwebutil.jar;C:\Oracle\Middleware\Oracle_Home\forms\java\frmall.jar;C:\Oracle\Middleware\Oracle_Home\forms\java\frmwebsocketjsi.jar;
~~~~
## 
If you encounter issues such as when running the config.cmd, for example you might see : ""=="" was unexpected at this time.  This occurs because you have spaces in the path to the java home. 
I strongly recommend that you do not have any spaces in any of the paths that might be required by the installer, or at the very least surround the paths with quotes (this may work, but is untried)