# Invoke-ADCGetTunnelglobaltunneltrafficpolicybinding

## SYNOPSIS
Get Tunnel configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetTunnelglobaltunneltrafficpolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetTunnelglobaltunneltrafficpolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the tunneltrafficpolicy that can be bound to tunnelglobal.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetTunnelglobaltunneltrafficpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetTunnelglobaltunneltrafficpolicybinding -GetAll
```

Get all tunnelglobal_tunneltrafficpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetTunnelglobaltunneltrafficpolicybinding -Count
```

Get the number of tunnelglobal_tunneltrafficpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetTunnelglobaltunneltrafficpolicybinding -name <string>
```

Get tunnelglobal_tunneltrafficpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetTunnelglobaltunneltrafficpolicybinding -Filter @{ 'name'='<value>' }
```

Get tunnelglobal_tunneltrafficpolicy_binding data with a filter.

## PARAMETERS

### -Count
If specified, the count of the tunnelglobal_tunneltrafficpolicy_binding object(s) will be returned.

```yaml
Type: SwitchParameter
Parameter Sets: Count
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Filter
Specify a filter.
-Filter @{ 'name'='\<value\>' }

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: @{ }
Accept pipeline input: False
Accept wildcard characters: False
```

### -GetAll
Retrieve all tunnelglobal_tunneltrafficpolicy_binding object(s).

```yaml
Type: SwitchParameter
Parameter Sets: GetAll
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCGetTunnelglobaltunneltrafficpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/tunnel/tunnelglobal_tunneltrafficpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

