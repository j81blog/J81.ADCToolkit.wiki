# Invoke-ADCAddLsnpoollsnipbinding

## SYNOPSIS
Add Lsn configuration Object.

## SYNTAX

```
Invoke-ADCAddLsnpoollsnipbinding [-Poolname] <String> [[-Ownernode] <Double>] [[-Lsnip] <String>] [-PassThru]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the lsnip that can be bound to lsnpool.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddLsnpoollsnipbinding -poolname <string>
```

An example how to add lsnpool_lsnip_binding configuration Object(s).

## PARAMETERS

### -Poolname
Name for the LSN pool.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Cannot be changed after the LSN pool is created.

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

### -Ownernode
ID(s) of cluster node(s) on which command is to be executed.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Lsnip
IPv4 address or a range of IPv4 addresses to be used as NAT IP address(es) for LSN.
After the pool is created, these IPv4 addresses are added to the Citrix ADC as Citrix ADC owned IP address of type LSN.
A maximum of 4096 IP addresses can be bound to an LSN pool.
An LSN IP address associated with an LSN pool cannot be shared with other LSN pools.
IP addresses specified for this parameter must not already exist on the Citrix ADC as any Citrix ADC owned IP addresses.
In the command line interface, separate the range with a hyphen.
For example: 10.102.29.30-10.102.29.189.
You can later remove some or all the LSN IP addresses from the pool, and add IP addresses to the LSN pool.
By default, arp is enabled on LSN IP address but, you can disable it using command - "set ns ip" .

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
Return details about the created lsnpool_lsnip_binding item.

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
File Name : Invoke-ADCAddLsnpoollsnipbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lsn/lsnpool_lsnip_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

