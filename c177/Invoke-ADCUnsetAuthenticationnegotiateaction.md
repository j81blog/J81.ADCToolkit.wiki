# Invoke-ADCUnsetAuthenticationnegotiateaction

## SYNOPSIS
Unset Authentication configuration Object.

## SYNTAX

```
Invoke-ADCUnsetAuthenticationnegotiateaction [[-Name] <String>] [[-domain] <Boolean>] [[-domainuser] <Boolean>]
 [[-domainuserpasswd] <Boolean>] [[-ou] <Boolean>] [[-defaultauthenticationgroup] <Boolean>]
 [[-ntlmpath] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Negotiate action resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetAuthenticationnegotiateaction -name <string>
```

An example how to unset authenticationnegotiateaction configuration Object(s).

## PARAMETERS

### -Name
Name for the AD KDC server profile (negotiate action). 
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and the hyphen (-), period (.) pound (#), space ( ), at (@), equals (=), colon (:), and underscore characters.
Cannot be changed after AD KDC server profile is created.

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

### -domain
Domain name of the service principal that represnts Citrix ADC.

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

### -domainuser
User name of the account that is mapped with Citrix ADC principal.
This can be given along with domain and password when keytab file is not available.
If username is given along with keytab file, then that keytab file will be searched for this user's credentials.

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

### -domainuserpasswd
Password of the account that is mapped to the Citrix ADC principal.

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

### -ou
Active Directory organizational units (OU) attribute.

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

### -defaultauthenticationgroup
This is the default group that is chosen when the authentication succeeds in addition to extracted groups.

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

### -ntlmpath
The path to the site that is enabled for NTLM authentication, including FQDN of the server.
This is used when clients fallback to NTLM.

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
File Name : Invoke-ADCUnsetAuthenticationnegotiateaction
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/authentication/authenticationnegotiateaction
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

