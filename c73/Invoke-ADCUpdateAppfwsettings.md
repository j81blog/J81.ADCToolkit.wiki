# Invoke-ADCUpdateAppfwsettings

## SYNOPSIS
Update Application Firewall configuration Object.

## SYNTAX

```
Invoke-ADCUpdateAppfwsettings [[-Defaultprofile] <String>] [[-Undefaction] <String>]
 [[-Sessiontimeout] <Double>] [[-Learnratelimit] <Double>] [[-Sessionlifetime] <Double>]
 [[-Sessioncookiename] <String>] [[-Clientiploggingheader] <String>] [[-Importsizelimit] <Double>]
 [[-Signatureautoupdate] <String>] [[-Signatureurl] <String>] [[-Cookiepostencryptprefix] <String>]
 [[-Logmalformedreq] <String>] [[-Geolocationlogging] <String>] [[-Ceflogging] <String>]
 [[-Entitydecoding] <String>] [[-Useconfigurablesecretkey] <String>] [[-Sessionlimit] <Double>]
 [[-Malformedreqaction] <String[]>] [[-Centralizedlearning] <String>] [[-Proxyserver] <String>]
 [[-Proxyport] <Int32>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for AS settings resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateAppfwsettings
```

An example how to update appfwsettings configuration Object(s).

## PARAMETERS

### -Defaultprofile
Profile to use when a connection does not match any policy.
Default setting is APPFW_BYPASS, which sends unmatched connections back to the Citrix ADC without attempting to filter them further.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Undefaction
Profile to use when an application firewall policy evaluates to undefined (UNDEF). 
An UNDEF event indicates an internal error condition.
The APPFW_BLOCK built-in profile is the default setting.
You can specify a different built-in or user-created profile as the UNDEF profile.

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

### -Sessiontimeout
Timeout, in seconds, after which a user session is terminated.
Before continuing to use the protected web site, the user must establish a new session by opening a designated start URL.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Learnratelimit
Maximum number of connections per second that the application firewall learning engine examines to generate new relaxations for learning-enabled security checks.
The application firewall drops any connections above this limit from the list of connections used by the learning engine.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sessionlifetime
Maximum amount of time (in seconds) that the application firewall allows a user session to remain active, regardless of user activity.
After this time, the user session is terminated.
Before continuing to use the protected web site, the user must establish a new session by opening a designated start URL.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sessioncookiename
Name of the session cookie that the application firewall uses to track user sessions. 
Must begin with a letter or number, and can consist of from 1 to 31 letters, numbers, and the hyphen (-) and underscore (_) symbols.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Clientiploggingheader
Name of an HTTP header that contains the IP address that the client used to connect to the protected web site or service.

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

### -Importsizelimit
Cumulative total maximum number of bytes in web forms imported to a protected web site.
If a user attempts to upload files with a total byte count higher than the specified limit, the application firewall blocks the request.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Signatureautoupdate
Flag used to enable/disable auto update signatures. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Signatureurl
URL to download the mapping file from server.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cookiepostencryptprefix
String that is prepended to all encrypted cookie values.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Logmalformedreq
Log requests that are so malformed that application firewall parsing doesn't occur. 
Possible values = ON, OFF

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

### -Geolocationlogging
Enable Geo-Location Logging in CEF format logs. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ceflogging
Enable CEF format logs. 
Possible values = ON, OFF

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

### -Entitydecoding
Transform multibyte (double- or half-width) characters to single width characters. 
Possible values = ON, OFF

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

### -Useconfigurablesecretkey
Use configurable secret key in AppFw operations. 
Possible values = ON, OFF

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

### -Sessionlimit
Maximum number of sessions that the application firewall allows to be active, regardless of user activity.
After the max_limit reaches, No more user session will be created .

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Malformedreqaction
flag to define action on malformed requests that application firewall cannot parse. 
Possible values = none, block, log, stats

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 19
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Centralizedlearning
Flag used to enable/disable ADM centralized learning. 
Possible values = ON, OFF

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

### -Proxyserver
Proxy Server IP to get updated signatures from AWS.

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

### -Proxyport
Proxy Server Port to get updated signatures from AWS. 
* in CLI is represented as 65535 in NITRO API

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 22
Default value: 0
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
File Name : Invoke-ADCUpdateAppfwsettings
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/appfw/appfwsettings/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

