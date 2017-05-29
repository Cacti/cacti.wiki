# Configure a Web Server #
Cacti functions with any web server which utilizes PHP and MySQL. It's up to the system admin to utilize Microsoft IIS, Apache, or something else.

## Microsoft IIS ##
### Install ###

  * [How to Install IIS 6 on Windows Server 2003](http://technet.microsoft.com/en-us/library/aa998483%28v=exchg.65%29.aspx)
  * [How to Install IIS 7.0/7.5 on Windows Server 2008 / R2](http://www.iis.net/learn/install/installing-iis-7/installing-iis-7-and-above-on-windows-server-2008-or-windows-server-2008-r2)
  * [How to Install IIS 8.0/8.5 on Windows Server 2012 R2](http://www.iis.net/learn/install/installing-iis-85/installing-iis-85-on-windows-server-2012-r2)
  
### Configure ###
Follow:
  * [Using FastCGI to Host PHP Applications on IIS 6](http://www.iis.net/fastcgi/phpon60)
  * [Using FastCGI to Host PHP Applications on IIS 7](http://www.iis.net/fastcgi/configuration)

After following the above guides:

<note>IIS6 has the IIS_WPG user account. IIS7 it's called IIS_IUSRS</note>

  - Give the COMPUTERNAME\IUSR_ and COMPUTERNAME\IIS_WPG users Read & Execute permissions to the file  C:\Windows\system32\cmd.exe.   Yes, this can be a large security hole, but it's required so RRDTool can be launched for graphing by the anonymous web account.  For slightly improved security, one can specify a separate custom //User account// which would be used for the /wwwroot/Cacti/ site.  Then, instead of using IUSR_ everywhere throughout this document, replace it with the custom User account.  This way, only a security hole in Cacti's code could exploit cmd.exe and not all sites on the IIS server.
    - Right click on **cmd.exe** and select **Properties**.
    - Click on the **Security** tab.
    - Select the **IUSR_** account
    - Click on **Read & Execute** in the Permissions box.
    - Repeat for the IIS_WPG user.
    - Click **OK**.
  - Both IUSR_ and IIS_WPG users will also need read permissions on  C:\Inetpub\wwwroot\cacti\ and its subfolders.
    - Right click on the folder C:\Inetpub\wwwroot\cacti and select **Properties**.
    - Click on the **Security** tab.
    - Click on **Add...** under the group or user names section.
    - Type in **IUSR_**COMPUTERNAME or click Advanced... and Find Now.  Repeat for the IIS_WPG account.
    - Click **OK** to close the select users or groups window.
    - Select the **IUSR_**COMPUTERNAME from the list.
    - Select **Read & Execute** from the Permissions box.
    - Repeat for the IIS_WPG account.
    - At the bottom of the Security tab, click on **Advanced....**
    - In the Permissions tab, click on **Replace permissions entries on all child objects with entries shown here that apply to child objects**.
    - Click **OK**.
    - Click **Yes** to the Security warning dialog box.
    - Click **OK** to close the properties window.
  - Give the IUSR_ and IIS_WPG users modify permissions to the folders C:\Inetpub\wwwroot\cacti\log\ and C:\Inetpub\wwwroot\cacti\rra\.
  - Completely stop and start the IIS service using the following commands from the command prompt.  Alternatively, use the Service MMC snap-in under Administrative Tools:<code>
net stop iisadmin
net start w3svc</code>
  - Install WOFF mimetypes<code>
%SystemRoot%\system32\inetsrv\appcmd.exe set config /section:staticContent /+"[fileExtension='.woff',mimeType='application/font-woff']"
%SystemRoot%\system32\inetsrv\appcmd.exe set config /section:staticContent /+"[fileExtension='.woff2',mimeType='application/font-woff2']"</code> 


\\
\\

## Apache ##
<note important>Make sure to stop the IIS web services before proceeding with the Apache installation **or** make sure Apache is configured on an alternate port.</note>


### Install ###
  - Download the latest version from [Apache Lounge](http://www.apachelounge.com/download/).
  - Make sure to read the [Windows specific notes](https://httpd.apache.org/docs/2.4/platform/windows.html) for other Windows tips.
  - Extract the ZIP file to C:\Apache2\ 
    - Edit \Apache2\conf\httpd.conf 
      - Set ServerRoot
      - Set ServerName
  - Manually run **httpd.exe** at a command prompt to check for errors.
  - Once error free, execute **httpd.exe -k install**