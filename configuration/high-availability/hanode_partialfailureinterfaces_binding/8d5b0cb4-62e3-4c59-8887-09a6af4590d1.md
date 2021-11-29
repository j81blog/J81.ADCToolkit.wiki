# Invoke-ADCGetHanodepartialfailureinterfacesbinding

## SYNOPSIS
Get High Availability configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetHanodepartialfailureinterfacesbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetHanodepartialfailureinterfacesbinding [-Id <Double>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetHanodepartialfailureinterfacesbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the partialfailureinterfaces that can be bound to hanode.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetHanodepartialfailureinterfacesbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetHanodepartialfailureinterfacesbinding -GetAll
```

Get all hanode_partialfailureinterfaces_binding data.

### EXAMPLE 3
```
Invoke-ADCGetHanodepartialfailureinterfacesbinding -Count
```

Get the number of hanode_partialfailureinterfaces_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetHanodepartialfailureinterfacesbinding -name <string>
```

Get hanode_partialfailureinterfaces_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetHanodepartialfailureinterfacesbinding -Filter @{ 'name'='<value>' }
```

Get hanode_partialfailureinterfaces_binding data with a filter.

## PARAMETERS

### -Id
Number that uniquely identifies the local node.
The ID of the local node is always 0.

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
If specified, the count of the hanode_partialfailureinterfaces_binding object(s) will be returned.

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
Retrieve all hanode_partialfailureinterfaces_binding object(s).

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
File Name : Invoke-ADCGetHanodepartialfailureinterfacesbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ha/hanode_partialfailureinterfaces_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

