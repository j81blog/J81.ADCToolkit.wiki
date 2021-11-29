# Invoke-ADCAddWisite

## SYNOPSIS
Add WebInterface configuration Object.

## SYNTAX

```
Invoke-ADCAddWisite [-Sitepath] <String> [[-Agurl] <String>] [[-Staurl] <String>] [[-Secondstaurl] <String>]
 [[-Sessionreliability] <String>] [[-Usetwotickets] <String>] [[-Authenticationpoint] <String>]
 [[-Agauthenticationmethod] <String>] [[-Wiauthenticationmethods] <String[]>]
 [[-Defaultcustomtextlocale] <String>] [[-Websessiontimeout] <Double>] [[-Defaultaccessmethod] <String>]
 [[-Logintitle] <String>] [[-Appwelcomemessage] <String>] [[-Welcomemessage] <String>] [[-Footertext] <String>]
 [[-Loginsysmessage] <String>] [[-Preloginbutton] <String>] [[-Preloginmessage] <String>]
 [[-Prelogintitle] <String>] [[-Domainselection] <String>] [[-Sitetype] <String>]
 [[-Userinterfacebranding] <String>] [[-Publishedresourcetype] <String>] [[-Kioskmode] <String>]
 [[-Showsearch] <String>] [[-Showrefresh] <String>] [[-Wiuserinterfacemodes] <String>]
 [[-Userinterfacelayouts] <String>] [[-Restrictdomains] <String>] [[-Logindomains] <String>]
 [[-Hidedomainfield] <String>] [[-Agcallbackurl] <String>] [-PassThru] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for WI site resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddWisite -sitepath <string>
```

An example how to add wisite configuration Object(s).

## PARAMETERS

### -Sitepath
Path to the Web Interface site being created on the Citrix ADC.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Agurl
Call back URL of the Gateway.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Staurl
URL of the Secure Ticket Authority (STA) server.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Secondstaurl
URL of the second Secure Ticket Authority (STA) server.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sessionreliability
Enable session reliability through Access Gateway. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: OFF
Accept pipeline input: False
Accept wildcard characters: False
```

### -Usetwotickets
Request tickets issued by two separate Secure Ticket Authorities (STA) when a resource is accessed. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: OFF
Accept pipeline input: False
Accept wildcard characters: False
```

### -Authenticationpoint
Authentication point for the Web Interface site. 
Possible values = WebInterface, AccessGateway

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Agauthenticationmethod
Method for authenticating a Web Interface site if you have specified Web Interface as the authentication point. 
Available settings function as follows: 
* Explicit - Users must provide a user name and password to log on to the Web Interface. 
* Anonymous - Users can log on to the Web Interface without providing a user name and password.
They have access to resources published for anonymous users. 
Possible values = Explicit, SmartCard

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Wiauthenticationmethods
The method of authentication to be used at Web Interface. 
Possible values = Explicit, Anonymous

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: Explicit
Accept pipeline input: False
Accept wildcard characters: False
```

### -Defaultcustomtextlocale
Default language for the Web Interface site. 
Possible values = German, English, Spanish, French, Japanese, Korean, Russian, Chinese_simplified, Chinese_traditional

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: English
Accept pipeline input: False
Accept wildcard characters: False
```

### -Websessiontimeout
Time-out, in minutes, for idle Web Interface browser sessions.
If a client's session is idle for a time that exceeds the time-out value, the Citrix ADC terminates the connection.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: 20
Accept pipeline input: False
Accept wildcard characters: False
```

### -Defaultaccessmethod
Default access method for clients accessing the Web Interface site. 
Note: Before you configure an access method based on the client IP address, you must enable USIP mode on the Web Interface service to make the client's IP address available with the Web Interface. 
Depending on whether the Web Interface site is configured to use an HTTP or HTTPS virtual server or to use access gateway, you can send clients or access gateway the IP address, or the alternate address, of a XenApp or XenDesktop server.
Or, you can send the IP address translated from a mapping entry, which defines mapping of an internal address and port to an external address and port. 
Note: In the Citrix ADC command line, mapping entries can be created by using the bind wi site command. 
Possible values = Direct, Alternate, Translated, GatewayDirect, GatewayAlternate, GatewayTranslated

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Logintitle
A custom login page title for the Web Interface site.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: "Welcome to Web Interface on NetScaler"
Accept pipeline input: False
Accept wildcard characters: False
```

### -Appwelcomemessage
Specifies localized text to appear at the top of the main content area of the Applications screen.
LanguageCode is en, de, es, fr, ja, or any other supported language identifier.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Welcomemessage
Localized welcome message that appears on the welcome area of the login screen.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Footertext
Localized text that appears in the footer area of all pages.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Loginsysmessage
Localized text that appears at the bottom of the main content area of the login screen.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Preloginbutton
Localized text that appears as the name of the pre-login message confirmation button.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 19
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Preloginmessage
Localized text that appears on the pre-login message page.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 20
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Prelogintitle
Localized text that appears as the title of the pre-login message page.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 21
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Domainselection
Domain names listed on the login screen for explicit authentication.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 22
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sitetype
Type of access to the Web Interface site.
Available settings function as follows: 
* XenApp/XenDesktop web site - Configures the Web Interface site for access by a web browser. 
* XenApp/XenDesktop services site - Configures the Web Interface site for access by the XenApp plug-in. 
Possible values = XenAppWeb, XenAppServices

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 23
Default value: XenAppWeb
Accept pipeline input: False
Accept wildcard characters: False
```

### -Userinterfacebranding
Specifies whether the site is focused towards users accessing applications or desktops.
Setting the parameter to Desktops changes the functionality of the site to improve the experience for XenDesktop users.
Citrix recommends using this setting for any deployment that includes XenDesktop. 
Possible values = Desktops, Applications

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 24
Default value: Applications
Accept pipeline input: False
Accept wildcard characters: False
```

### -Publishedresourcetype
Method for accessing the published XenApp and XenDesktop resources. 
Available settings function as follows: 
* Online - Allows applications to be launched on the XenApp and XenDesktop servers. 
* Offline - Allows streaming of applications to the client. 
* DualMode - Allows both online and offline modes. 
Possible values = Online, Offline, DualMode

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 25
Default value: Online
Accept pipeline input: False
Accept wildcard characters: False
```

### -Kioskmode
User settings do not persist from one session to another. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 26
Default value: OFF
Accept pipeline input: False
Accept wildcard characters: False
```

### -Showsearch
Enables search option on XenApp websites. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 27
Default value: OFF
Accept pipeline input: False
Accept wildcard characters: False
```

### -Showrefresh
Provides the Refresh button on the applications screen. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 28
Default value: OFF
Accept pipeline input: False
Accept wildcard characters: False
```

### -Wiuserinterfacemodes
Appearance of the login screen. 
* Simple - Only the login fields for the selected authentication method are displayed. 
* Advanced - Displays the navigation bar, which provides access to the pre-login messages and preferences screens. 
Possible values = SIMPLE, ADVANCED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 29
Default value: SIMPLE
Accept pipeline input: False
Accept wildcard characters: False
```

### -Userinterfacelayouts
Specifies whether or not to use the compact user interface. 
Possible values = AUTO, NORMAL, COMPACT

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 30
Default value: AUTO
Accept pipeline input: False
Accept wildcard characters: False
```

### -Restrictdomains
The RestrictDomains setting is used to enable/disable domain restrictions.
If domain restriction is enabled, the LoginDomains list is used for validating the login domain.
It is applied to all the authentication methods except Anonymous for XenApp Web and XenApp Services sites. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 31
Default value: OFF
Accept pipeline input: False
Accept wildcard characters: False
```

### -Logindomains
\[List of NetBIOS domain names\], Domain names to use for access restriction. 
Only takes effect when used in conjunction with the RestrictDomains setting.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 32
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Hidedomainfield
The HideDomainField setting is used to control whether the domain field is displayed on the logon screen. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 33
Default value: OFF
Accept pipeline input: False
Accept wildcard characters: False
```

### -Agcallbackurl
Callback AGURL to which Web Interface contacts.
.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 34
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created wisite item.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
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
File Name : Invoke-ADCAddWisite
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/wi/wisite/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

