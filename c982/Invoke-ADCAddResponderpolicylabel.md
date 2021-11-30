# Invoke-ADCAddResponderpolicylabel

## SYNOPSIS
Add Responder configuration Object.

## SYNTAX

```
Invoke-ADCAddResponderpolicylabel [-Labelname] <String> [[-Policylabeltype] <String>] [[-Comment] <String>]
 [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for responder policy label resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddResponderpolicylabel -labelname <string>
```

An example how to add responderpolicylabel configuration Object(s).

## PARAMETERS

### -Labelname
Name for the responder policy label.
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and the hyphen (-), period (.) hash (#), space ( ), at (@), equals (=), colon (:), and underscore characters.
Cannot be changed after the responder policy label is added.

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

### -Policylabeltype
Type of responses sent by the policies bound to this policy label.
Types are: 
* HTTP - HTTP responses. 
* OTHERTCP - NON-HTTP TCP responses. 
* SIP_UDP - SIP responses. 
* RADIUS - RADIUS responses. 
* MYSQL - SQL responses in MySQL format. 
* MSSQL - SQL responses in Microsoft SQL format. 
* NAT - NAT response. 
* MQTT - Trigger policies bind with MQTT type. 
* MQTT_JUMBO - Trigger policies bind with MQTT Jumbo type. 
Possible values = HTTP, OTHERTCP, SIP_UDP, SIP_TCP, MYSQL, MSSQL, NAT, DIAMETER, RADIUS, DNS, MQTT, MQTT_JUMBO, QUIC_BRIDGE, HTTP_QUIC

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: HTTP
Accept pipeline input: False
Accept wildcard characters: False
```

### -Comment
Any comments to preserve information about this responder policy label.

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

### -PassThru
Return details about the created responderpolicylabel item.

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
File Name : Invoke-ADCAddResponderpolicylabel
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/responder/responderpolicylabel/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

