# Invoke-ADCGetLinksetinterfacebinding

## SYNOPSIS
Get Network configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetLinksetinterfacebinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetLinksetinterfacebinding [-Id <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetLinksetinterfacebinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the interface that can be bound to linkset.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetLinksetinterfacebinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetLinksetinterfacebinding -GetAll
```

Get all linkset_interface_binding data.

### EXAMPLE 3
```
Invoke-ADCGetLinksetinterfacebinding -Count
```

Get the number of linkset_interface_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetLinksetinterfacebinding -name <string>
```

Get linkset_interface_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetLinksetinterfacebinding -Filter @{ 'name'='<value>' }
```

Get linkset_interface_binding data with a filter.

## PARAMETERS

### -Id
ID of the linkset to which to bind the interfaces.

```yaml
Type: String
Parameter Sets: GetByResource
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Count
If specified, the count of the linkset_interface_binding object(s) will be returned.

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
Retrieve all linkset_interface_binding object(s).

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
File Name : Invoke-ADCGetLinksetinterfacebinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/network/linkset_interface_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

