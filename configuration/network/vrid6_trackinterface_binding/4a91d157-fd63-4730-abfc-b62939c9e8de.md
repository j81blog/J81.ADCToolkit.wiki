# Invoke-ADCGetVrid6trackinterfacebinding

## SYNOPSIS
Get Network configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetVrid6trackinterfacebinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetVrid6trackinterfacebinding [-Id <Double>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetVrid6trackinterfacebinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the trackinterface that can be bound to vrid6.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetVrid6trackinterfacebinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetVrid6trackinterfacebinding -GetAll
```

Get all vrid6_trackinterface_binding data.

### EXAMPLE 3
```
Invoke-ADCGetVrid6trackinterfacebinding -Count
```

Get the number of vrid6_trackinterface_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetVrid6trackinterfacebinding -name <string>
```

Get vrid6_trackinterface_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetVrid6trackinterfacebinding -Filter @{ 'name'='<value>' }
```

Get vrid6_trackinterface_binding data with a filter.

## PARAMETERS

### -Id
Integer value that uniquely identifies a VMAC6 address.

```yaml
Type: Double
Parameter Sets: GetByResource
Aliases:

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Count
If specified, the count of the vrid6_trackinterface_binding object(s) will be returned.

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
Retrieve all vrid6_trackinterface_binding object(s).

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
File Name : Invoke-ADCGetVrid6trackinterfacebinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/network/vrid6_trackinterface_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

