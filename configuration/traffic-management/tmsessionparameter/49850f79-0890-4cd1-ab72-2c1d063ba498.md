# Invoke-ADCUpdateTmsessionparameter

## SYNOPSIS
Update Traffic Management configuration Object.

## SYNTAX

```
Invoke-ADCUpdateTmsessionparameter [[-Sesstimeout] <Double>] [[-Defaultauthorizationaction] <String>]
 [[-Sso] <String>] [[-Ssocredential] <String>] [[-Ssodomain] <String>] [[-Kcdaccount] <String>]
 [[-Httponlycookie] <String>] [[-Persistentcookie] <String>] [[-Persistentcookievalidity] <Double>]
 [[-Homepage] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for session parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateTmsessionparameter
```

An example how to update tmsessionparameter configuration Object(s).

## PARAMETERS

### -Sesstimeout
Session timeout, in minutes.
If there is no traffic during the timeout period, the user is disconnected and must reauthenticate to access the intranet resources.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Defaultauthorizationaction
Allow or deny access to content for which there is no specific authorization policy. 
Possible values = ALLOW, DENY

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

### -Sso
Log users on to all web applications automatically after they authenticate, or pass users to the web application logon page to authenticate for each application.
Note that this configuration does not honor the following authentication types for security reason.
BASIC, DIGEST, and NTLM (without Negotiate NTLM2 Key or Negotiate Sign Flag).
Use TM TrafficAction to configure SSO for these authentication types. 
Possible values = ON, OFF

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

### -Ssocredential
Use primary or secondary authentication credentials for single sign-on. 
Possible values = PRIMARY, SECONDARY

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

### -Ssodomain
Domain to use for single sign-on.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Kcdaccount
Kerberos constrained delegation account name.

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

### -Httponlycookie
Allow only an HTTP session cookie, in which case the cookie cannot be accessed by scripts. 
Possible values = YES, NO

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

### -Persistentcookie
Use persistent SSO cookies for the traffic session.
A persistent cookie remains on the user device and is sent with each HTTP request.
The cookie becomes stale if the session ends. 
Possible values = ON, OFF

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

### -Persistentcookievalidity
Integer specifying the number of minutes for which the persistent cookie remains valid.
Can be set only if the persistence cookie setting is enabled.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Homepage
Web address of the home page that a user is displayed when authentication vserver is bookmarked and used to login.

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
File Name : Invoke-ADCUpdateTmsessionparameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/tm/tmsessionparameter/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

