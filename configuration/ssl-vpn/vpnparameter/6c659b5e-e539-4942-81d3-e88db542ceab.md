# Invoke-ADCUnsetVpnparameter

## SYNOPSIS
Unset SSL VPN configuration Object.

## SYNTAX

```
Invoke-ADCUnsetVpnparameter [[-httpport] <Boolean>] [[-winsip] <Boolean>] [[-dnsvservername] <Boolean>]
 [[-splitdns] <Boolean>] [[-icauseraccounting] <Boolean>] [[-sesstimeout] <Boolean>]
 [[-clientsecurity] <Boolean>] [[-clientsecuritygroup] <Boolean>] [[-smartgroup] <Boolean>]
 [[-clientsecuritymessage] <Boolean>] [[-clientsecuritylog] <Boolean>] [[-authorizationgroup] <Boolean>]
 [[-clientidletimeout] <Boolean>] [[-allprotocolproxy] <Boolean>] [[-httpproxy] <Boolean>]
 [[-ftpproxy] <Boolean>] [[-socksproxy] <Boolean>] [[-gopherproxy] <Boolean>] [[-sslproxy] <Boolean>]
 [[-proxyexception] <Boolean>] [[-forcecleanup] <Boolean>] [[-clientoptions] <Boolean>]
 [[-clientconfiguration] <Boolean>] [[-loginscript] <Boolean>] [[-logoutscript] <Boolean>]
 [[-homepage] <Boolean>] [[-proxy] <Boolean>] [[-wihome] <Boolean>] [[-citrixreceiverhome] <Boolean>]
 [[-wiportalmode] <Boolean>] [[-iipdnssuffix] <Boolean>] [[-forcedtimeout] <Boolean>]
 [[-forcedtimeoutwarning] <Boolean>] [[-defaultauthorizationaction] <Boolean>] [[-ntdomain] <Boolean>]
 [[-clientlessvpnmode] <Boolean>] [[-emailhome] <Boolean>] [[-clientlessmodeurlencoding] <Boolean>]
 [[-clientlesspersistentcookie] <Boolean>] [[-allowedlogingroups] <Boolean>] [[-apptokentimeout] <Boolean>]
 [[-mdxtokentimeout] <Boolean>] [[-storefronturl] <Boolean>] [[-uitheme] <Boolean>] [[-kcdaccount] <Boolean>]
 [[-rdpclientprofilename] <Boolean>] [[-windowspluginupgrade] <Boolean>] [[-macpluginupgrade] <Boolean>]
 [[-linuxpluginupgrade] <Boolean>] [[-iconwithreceiver] <Boolean>] [[-userdomains] <Boolean>]
 [[-alwaysonprofilename] <Boolean>] [[-autoproxyurl] <Boolean>] [[-pcoipprofilename] <Boolean>]
 [[-advancedclientlessvpnmode] <Boolean>] [[-fqdnspoofedip] <Boolean>] [[-splittunnel] <Boolean>]
 [[-locallanaccess] <Boolean>] [[-rfc1918] <Boolean>] [[-spoofiip] <Boolean>] [[-killconnections] <Boolean>]
 [[-transparentinterception] <Boolean>] [[-windowsclienttype] <Boolean>] [[-proxylocalbypass] <Boolean>]
 [[-clientcleanupprompt] <Boolean>] [[-sso] <Boolean>] [[-ssocredential] <Boolean>]
 [[-windowsautologon] <Boolean>] [[-usemip] <Boolean>] [[-useiip] <Boolean>] [[-clientdebug] <Boolean>]
 [[-icaproxy] <Boolean>] [[-clientchoices] <Boolean>] [[-epaclienttype] <Boolean>]
 [[-encryptcsecexp] <Boolean>] [[-securebrowse] <Boolean>] [[-clientversions] <Boolean>]
 [[-icasessiontimeout] <Boolean>] [[-backendserversni] <Boolean>] [[-backendcertvalidation] <Boolean>]
 [[-netmask] <Boolean>] [[-samesite] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for VPN parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetVpnparameter
```

An example how to unset vpnparameter configuration Object(s).

## PARAMETERS

### -httpport
Destination port numbers other than port 80, added as a comma-separated list.
Traffic to these ports is processed as HTTP traffic, which allows functionality, such as HTTP authorization and single sign-on to a web application to work.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -winsip
WINS server IP address to add to Citrix Gateway for name resolution.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -dnsvservername
Name of the DNS virtual server for the user session.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -splitdns
Route the DNS requests to the local DNS server configured on the user device, or Citrix Gateway (remote), or both. 
Possible values = LOCAL, REMOTE, BOTH

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -icauseraccounting
The name of the radiusPolicy to use for RADIUS user accounting info on the session.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -sesstimeout
Number of minutes after which the session times out.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -clientsecurity
Specify the client security check for the user device to permit a Citrix Gateway session.
The web address or IP address is not included in the expression for the client security check.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -clientsecuritygroup
The client security group that will be assigned on failure of the client security check.
Users can in general be organized into Groups.
In this case, the Client Security Group may have a more restrictive security policy.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -smartgroup
This is the default group that is chosen when the authentication succeeds in addition to extracted groups.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -clientsecuritymessage
The client security message that will be displayed on failure of the client security check.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -clientsecuritylog
Specifies whether or not to display all failed Client Security scans to the end user. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -authorizationgroup
Comma-separated list of groups in which the user is placed when none of the groups that the user is a part of is configured on Citrix Gateway.
The authorization policy can be bound to these groups to control access to the resources.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -clientidletimeout
Time, in minutes, after which to time out the user session if Citrix Gateway does not detect mouse or keyboard activity.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -allprotocolproxy
IP address of the proxy server to use for all protocols supported by Citrix Gateway.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -httpproxy
IP address of the proxy server to be used for HTTP access for all subsequent connections to the internal network.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -ftpproxy
IP address of the proxy server to be used for FTP access for all subsequent connections to the internal network.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -socksproxy
IP address of the proxy server to be used for SOCKS access for all subsequent connections to the internal network.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -gopherproxy
IP address of the proxy server to be used for GOPHER access for all subsequent connections to the internal network.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 19
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -sslproxy
IP address of the proxy server to be used for SSL access for all subsequent connections to the internal network.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 20
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -proxyexception
Proxy exception string that will be configured in the browser for bypassing the previously configured proxies.
Allowed only if proxy type is Browser.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 21
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -forcecleanup
Force cache clean-up when the user closes a session.
You can specify all, none, or any combination of the client-side items. 
Possible values = none, all, cookie, addressbar, plugin, filesystemapplication, application, applicationdata, clientcertificate, autocomplete, cache

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 22
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -clientoptions
Display only the configured menu options when you select the "Configure Citrix Gateway" option in the Citrix Gateway Plug-in's system tray icon for Windows. 
Possible values = none, all, services, filetransfer, configuration

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 23
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -clientconfiguration
Allow users to change client Debug logging level in Configuration tab of the Citrix Gateway Plug-in for Windows. 
Possible values = none, trace

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 24
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -loginscript
Path to the logon script that is run when a session is established.
Separate multiple scripts by using comma.
A "$" in the path signifies that the word following the "$" is an environment variable.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 25
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -logoutscript
Path to the logout script.
Separate multiple scripts by using comma.
A "$" in the path signifies that the word following the "$" is an environment variable.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 26
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -homepage
Web address of the home page that appears when users log on.
Otherwise, users receive the default home page for Citrix Gateway, which is the Access Interface.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 27
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -proxy
Set options to apply proxy for accessing the internal resources.
Available settings function as follows: 
* BROWSER - Proxy settings are configured only in Internet Explorer and Firefox browsers. 
* NS - Proxy settings are configured on the Citrix ADC. 
* OFF - Proxy settings are not configured. 
Possible values = BROWSER, NS, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 28
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -wihome
Web address of the Web Interface server, such as http://\<ipAddress\>/Citrix/XenApp, or Receiver for Web, which enumerates the virtualized resources, such as XenApp, XenDesktop, and cloud applications.
This web address is used as the home page in ICA proxy mode. 
If Client Choices is ON, you must configure this setting.
Because the user can choose between FullClient and ICAProxy, the user may see a different home page.
An Internet web site may appear if the user gets the FullClient option, or a Web Interface site if the user gets the ICAProxy option.
If the setting is not configured, the XenApp option does not appear as a client choice.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 29
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -citrixreceiverhome
Web address for the Citrix Receiver home page.
Configure Citrix Gateway so that when users log on to the appliance, the Citrix Gateway Plug-in opens a web browser that allows single sign-on to the Citrix Receiver home page.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 30
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -wiportalmode
Layout on the Access Interface.
The COMPACT value indicates the use of small icons. 
Possible values = NORMAL, COMPACT

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 31
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -iipdnssuffix
An intranet IP DNS suffix.
When a user logs on to Citrix Gateway and is assigned an IP address, a DNS record for the user name and IP address combination is added to the Citrix Gateway DNS cache.
You can configure a DNS suffix to append to the user name when the DNS record is added to the cache.
You can reach to the host from where the user is logged on by using the user's name, which can be easier to remember than an IP address.
When the user logs off from Citrix Gateway, the record is removed from the DNS cache.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 32
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -forcedtimeout
Force a disconnection from the Citrix Gateway Plug-in with Citrix Gateway after a specified number of minutes.
If the session closes, the user must log on again.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 33
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -forcedtimeoutwarning
Number of minutes to warn a user before the user session is disconnected.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 34
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -defaultauthorizationaction
Specify the network resources that users have access to when they log on to the internal network.
The default setting for authorization is to deny access to all network resources.
Citrix recommends using the default global setting and then creating authorization policies to define the network resources users can access.
If you set the default authorization policy to DENY, you must explicitly authorize access to any network resource, which improves security. 
Possible values = ALLOW, DENY

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 35
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -ntdomain
Single sign-on domain to use for single sign-on to applications in the internal network.
This setting can be overwritten by the domain that users specify at the time of logon or by the domain that the authentication server returns.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 36
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -clientlessvpnmode
Enable clientless access for web, XenApp or XenDesktop, and FileShare resources without installing the Citrix Gateway Plug-in.
Available settings function as follows: 
* ON - Allow only clientless access. 
* OFF - Allow clientless access after users log on with the Citrix Gateway Plug-in. 
* DISABLED - Do not allow clientless access. 
Possible values = ON, OFF, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 37
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -emailhome
Web address for the web-based email, such as Outlook Web Access.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 38
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -clientlessmodeurlencoding
When clientless access is enabled, you can choose to encode the addresses of internal web applications or to leave the address as clear text.
Available settings function as follows: 
* OPAQUE - Use standard encoding mechanisms to make the domain and protocol part of the resource unclear to users. 
* TRANSPARENT - Do not encode the web address and make it visible to users. 
* ENCRYPT - Allow the domain and protocol to be encrypted using a session key.
When the web address is encrypted, the URL is different for each user session for the same web resource.
If users bookmark the encoded web address, save it in the web browser and then log off, they cannot connect to the web address when they log on and use the bookmark.
If users save the encrypted bookmark in the Access Interface during their session, the bookmark works each time the user logs on. 
Possible values = TRANSPARENT, OPAQUE, ENCRYPT

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 39
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -clientlesspersistentcookie
State of persistent cookies in clientless access mode.
Persistent cookies are required for accessing certain features of SharePoint, such as opening and editing Microsoft Word, Excel, and PowerPoint documents hosted on the SharePoint server.
A persistent cookie remains on the user device and is sent with each HTTP request.
Citrix Gateway encrypts the persistent cookie before sending it to the plug-in on the user device, and refreshes the cookie periodically as long as the session exists.
The cookie becomes stale if the session ends.
Available settings function as follows: 
* ALLOW - Enable persistent cookies.
Users can open and edit Microsoft documents stored in SharePoint. 
* DENY - Disable persistent cookies.
Users cannot open and edit Microsoft documents stored in SharePoint. 
* PROMPT - Prompt users to allow or deny persistent cookies during the session.
Persistent cookies are not required for clientless access if users do not connect to SharePoint. 
Possible values = ALLOW, DENY, PROMPT

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 40
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -allowedlogingroups
Specify groups that have permission to log on to Citrix Gateway.
Users who do not belong to this group or groups are denied access even if they have valid credentials.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 41
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -apptokentimeout
The timeout value in seconds for tokens to access XenMobile applications.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 42
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -mdxtokentimeout
Validity of MDX Token in minutes.
This token is used for mdx services to access backend and valid HEAD and GET request.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 43
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -storefronturl
Web address for StoreFront to be used in this session for enumeration of resources from XenApp or XenDesktop.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 44
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -uitheme
Set VPN UI Theme to Green-Bubble, Caxton or Custom; default is Caxton. 
Possible values = DEFAULT, GREENBUBBLE, CUSTOM

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 45
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -kcdaccount
The KCD account details to be used in SSO.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 46
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -rdpclientprofilename
Name of the RDP profile associated with the vserver.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 47
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -windowspluginupgrade
Option to set plugin upgrade behaviour for Win. 
Possible values = Always, Essential, Never

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 48
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -macpluginupgrade
Option to set plugin upgrade behaviour for Mac. 
Possible values = Always, Essential, Never

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 49
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -linuxpluginupgrade
Option to set plugin upgrade behaviour for Linux. 
Possible values = Always, Essential, Never

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 50
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -iconwithreceiver
Option to decide whether to show plugin icon along with receiver icon. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 51
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -userdomains
List of user domains specified as comma seperated value.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 52
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -alwaysonprofilename
Name of the AlwaysON profile.
The builtin profile named none can be used to explicitly disable AlwaysON.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 53
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -autoproxyurl
URL to auto proxy config file.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 54
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -pcoipprofilename
Name of the PCOIP profile.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 55
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -advancedclientlessvpnmode
Option to enable/disable Advanced ClientlessVpnMode.
Additionaly, it can be set to STRICT to block Classic ClientlessVpnMode while in AdvancedClientlessMode. 
Possible values = ENABLED, DISABLED, STRICT

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 56
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -fqdnspoofedip
Spoofed IP address range that can be used by client for FQDN based split tunneling.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 57
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -splittunnel
Send, through the tunnel, traffic only for intranet applications that are defined in Citrix Gateway.
Route all other traffic directly to the Internet.
The OFF setting routes all traffic through Citrix Gateway.
With the REVERSE setting, intranet applications define the network traffic that is not intercepted.
All network traffic directed to internal IP addresses bypasses the VPN tunnel, while other traffic goes through Citrix Gateway.
Reverse split tunneling can be used to log all non-local LAN traffic.
For example, if users have a home network and are logged on through the Citrix Gateway Plug-in, network traffic destined to a printer or another device within the home network is not intercepted. 
Possible values = ON, OFF, REVERSE

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 58
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -locallanaccess
Set local LAN access.
If split tunneling is OFF, and you set local LAN access to ON, the local client can route traffic to its local interface.
When the local area network switch is specified, this combination of switches is useful.
The client can allow local LAN access to devices that commonly have non-routable addresses, such as local printers or local file servers. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 59
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -rfc1918
As defined in the local area network, allow only the following local area network addresses to bypass the VPN tunnel when the local LAN access feature is enabled: 
* 10.*.*.*, 
* 172.16.*.*, 
* 192.168.*.*. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 60
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -spoofiip
Indicate whether or not the application requires IP spoofing, which routes the connection to the intranet application through the virtual adapter. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 61
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -killconnections
Specify whether the Citrix Gateway Plug-in should disconnect all preexisting connections, such as the connections existing before the user logged on to Citrix Gateway, and prevent new incoming connections on the Citrix Gateway Plug-in for Windows and MAC when the user is connected to Citrix Gateway and split tunneling is disabled. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 62
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -transparentinterception
Allow access to network resources by using a single IP address and subnet mask or a range of IP addresses.
The OFF setting sets the mode to proxy, in which you configure destination and source IP addresses and port numbers.
If you are using the Citrix Gateway Plug-in for Windows, set this parameter to ON, in which the mode is set to transparent.
If you are using the Citrix Gateway Plug-in for Java, set this parameter to OFF. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 63
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -windowsclienttype
The Windows client type.
Choose between two types of Windows Client\ 
a) Application Agent - which always runs in the task bar as a standalone application and also has a supporting service which runs permanently when installed\ 
b) Activex Control - ActiveX control run by Microsoft Internet Explorer. 
Possible values = AGENT, PLUGIN

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 64
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -proxylocalbypass
Bypass proxy server for local addresses option in Internet Explorer and Firefox proxy server settings. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 65
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -clientcleanupprompt
Prompt for client-side cache clean-up when a client-initiated session closes. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 66
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -sso
Set single sign-on (SSO) for the session.
When the user accesses a server, the user's logon credentials are passed to the server for authentication. 
NOTE : This configuration does not honor the following authentication types for security reason.
BASIC, DIGEST, and NTLM (without Negotiate NTLM2 Key or Negotiate Sign Flag).
Use VPN TrafficAction to configure SSO for these authentication types. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 67
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -ssocredential
Specify whether to use the primary or secondary authentication credentials for single sign-on to the server. 
Possible values = PRIMARY, SECONDARY

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 68
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -windowsautologon
Enable or disable the Windows Auto Logon for the session.
If a VPN session is established after this setting is enabled, the user is automatically logged on by using Windows credentials after the system is restarted. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 69
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -usemip
Enable or disable the use of a unique IP address alias, or a mapped IP address, as the client IP address for each client session.
Allow Citrix Gateway to use the mapped IP address as an intranet IP address when all other IP addresses are not available. 
When IP pooling is configured and the mapped IP is used as an intranet IP address, the mapped IP address is used when an intranet IP address cannot be assigned. 
Possible values = NS, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 70
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -useiip
Define IP address pool options.
Available settings function as follows: 
* SPILLOVER - When an address pool is configured and the mapped IP is used as an intranet IP address, the mapped IP address is used when an intranet IP address cannot be assigned. 
* NOSPILLOVER - When intranet IP addresses are enabled and the mapped IP address is not used, the Transfer Login page appears for users who have used all available intranet IP addresses. 
* OFF - Address pool is not configured. 
Possible values = NOSPILLOVER, SPILLOVER, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 71
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -clientdebug
Set the trace level on Citrix Gateway.
Technical support technicians use these debug logs for in-depth debugging and troubleshooting purposes.
Available settings function as follows: 
* DEBUG - Detailed debug messages are collected and written into the specified file. 
* STATS - Application audit level error messages and debug statistic counters are written into the specified file. 
* EVENTS - Application audit-level error messages are written into the specified file. 
* OFF - Only critical events are logged into the Windows Application Log. 
Possible values = debug, stats, events, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 72
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -icaproxy
Enable ICA proxy to configure secure Internet access to servers running Citrix XenApp or XenDesktop by using Citrix Receiver instead of the Citrix Gateway Plug-in. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 73
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -clientchoices
Provide users with multiple logon options.
With client choices, users have the option of logging on by using the Citrix Gateway Plug-in for Windows, Citrix Gateway Plug-in for Java, the Web Interface, or clientless access from one location.
Depending on how Citrix Gateway is configured, users are presented with up to three icons for logon choices.
The most common are the Citrix Gateway Plug-in for Windows, Web Interface, and clientless access. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 74
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -epaclienttype
Choose between two types of End point Windows Client 
a) Application Agent - which always runs in the task bar as a standalone application and also has a supporting service which runs permanently when installed 
b) Activex Control - ActiveX control run by Microsoft Internet Explorer. 
Possible values = AGENT, PLUGIN

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 75
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -encryptcsecexp
Enable encryption of client security expressions. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 76
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -securebrowse
Allow users to connect through Citrix Gateway to network resources from iOS and Android mobile devices with Citrix Receiver.
Users do not need to establish a full VPN tunnel to access resources in the secure network. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 77
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -clientversions
checkversion api.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 78
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -icasessiontimeout
Enable or disable ica session timeout.
If enabled and in case AAA session gets terminated, ICA connections associated with that will also get terminated. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 79
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -backendserversni
enables sni extension for backend server handshakes. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 80
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -backendcertvalidation
enables backend server certificate validation. 
Possible values = ENABLED, DISABLED

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 81
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -netmask
The netmask for the spoofed ip address.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 82
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -samesite
SameSite attribute value for Cookies generated in VPN context.
This attribute value will be appended only for the cookies which are specified in the builtin patset ns_cookies_samesite. 
Possible values = None, LAX, STRICT

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 83
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCUnsetVpnparameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/vpn/vpnparameter
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

