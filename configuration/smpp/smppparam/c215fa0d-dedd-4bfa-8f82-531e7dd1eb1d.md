# Invoke-ADCUnsetSmppparam

## SYNOPSIS
Unset Smpp configuration Object.

## SYNTAX

```
Invoke-ADCUnsetSmppparam [[-clientmode] <Boolean>] [[-msgqueue] <Boolean>] [[-msgqueuesize] <Boolean>]
 [[-addrton] <Boolean>] [[-addrnpi] <Boolean>] [[-addrrange] <Boolean>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for SMPP configuration parameters resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetSmppparam
```

An example how to unset smppparam configuration Object(s).

## PARAMETERS

### -clientmode
Mode in which the client binds to the ADC.
Applicable settings function as follows: 
* TRANSCEIVER - Client can send and receive messages to and from the message center. 
* TRANSMITTERONLY - Client can only send messages. 
* RECEIVERONLY - Client can only receive messages. 
Possible values = TRANSCEIVER, TRANSMITTERONLY, RECEIVERONLY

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

### -msgqueue
Queue SMPP messages if a client that is capable of receiving the destination address messages is not available. 
Possible values = ON, OFF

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

### -msgqueuesize
Maximum number of SMPP messages that can be queued.
After the limit is reached, the Citrix ADC sends a deliver_sm_resp PDU, with an appropriate error message, to the message center.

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

### -addrton
Type of Number, such as an international number or a national number, used in the ESME address sent in the bind request.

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

### -addrnpi
Numbering Plan Indicator, such as landline, data, or WAP client, used in the ESME address sent in the bind request.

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

### -addrrange
Set of SME addresses, sent in the bind request, serviced by the ESME.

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
File Name : Invoke-ADCUnsetSmppparam
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/smpp/smppparam
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

