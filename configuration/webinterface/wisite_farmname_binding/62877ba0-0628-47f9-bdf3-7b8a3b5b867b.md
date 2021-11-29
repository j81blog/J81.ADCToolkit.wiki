# Invoke-ADCAddWisitefarmnamebinding

## SYNOPSIS
Add WebInterface configuration Object.

## SYNTAX

```
Invoke-ADCAddWisitefarmnamebinding [-Sitepath] <String> [[-Farmname] <String>] [[-Xmlserveraddresses] <String>]
 [[-Groups] <String>] [[-Recoveryfarm] <String>] [[-Xmlport] <Double>] [[-Transport] <String>]
 [[-Sslrelayport] <Double>] [[-Loadbalance] <String>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the farmname that can be bound to wisite.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddWisitefarmnamebinding -sitepath <string>
```

An example how to add wisite_farmname_binding configuration Object(s).

## PARAMETERS

### -Sitepath
Path to the Web Interface site.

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

### -Farmname
Name for the logical representation of a XenApp or XenDesktop farm to be bound to the Web Interface site.
Must begin with an ASCII alphabetic or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.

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

### -Xmlserveraddresses
Comma-separated IP addresses or host names of XenApp or XenDesktop servers providing XML services.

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

### -Groups
Active Directory groups that are permitted to enumerate resources from server farms.
Including a setting for this parameter activates the user roaming feature.
A maximum of 512 user groups can be specified for each farm defined with the Farm\<n\> parameter.
The groups must be comma separated.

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

### -Recoveryfarm
Binded farm is set as a recovery farm. 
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

### -Xmlport
Port number at which to contact the XML service.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Transport
Transport protocol to use for transferring data, related to the Web Interface site, between the Citrix ADC and the XML service. 
Possible values = HTTP, HTTPS, SSLRELAY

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

### -Sslrelayport
TCP port at which the XenApp or XenDesktop servers listenfor SSL Relay traffic from the Citrix ADC.
This parameter is required if you have set SSL Relay as the transport protocol.
Web Interface uses root certificates when authenticating a server running SSL Relay.
Make sure that all the servers running SSL Relay are configured to listen on the same port.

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

### -Loadbalance
Use all the XML servers (load balancing mode) or only one server (failover mode). 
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

### -PassThru
Return details about the created wisite_farmname_binding item.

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
File Name : Invoke-ADCAddWisitefarmnamebinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/wi/wisite_farmname_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

