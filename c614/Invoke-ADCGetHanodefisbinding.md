# Invoke-ADCGetHanodefisbinding

## SYNOPSIS
Get High Availability configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetHanodefisbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetHanodefisbinding [-Id <Double>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetHanodefisbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the fis that can be bound to hanode.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetHanodefisbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetHanodefisbinding -GetAll
```

Get all hanode_fis_binding data.

### EXAMPLE 3
```
Invoke-ADCGetHanodefisbinding -Count
```

Get the number of hanode_fis_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetHanodefisbinding -name <string>
```

Get hanode_fis_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetHanodefisbinding -Filter @{ 'name'='<value>' }
```

Get hanode_fis_binding data with a filter.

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
If specified, the count of the hanode_fis_binding object(s) will be returned.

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
Retrieve all hanode_fis_binding object(s).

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
File Name : Invoke-ADCGetHanodefisbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ha/hanode_fis_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

