# Invoke-ADCGetSystemgroupsystemcmdpolicybinding

## SYNOPSIS
Get System configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetSystemgroupsystemcmdpolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetSystemgroupsystemcmdpolicybinding [-Groupname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetSystemgroupsystemcmdpolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the systemcmdpolicy that can be bound to systemgroup.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSystemgroupsystemcmdpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetSystemgroupsystemcmdpolicybinding -GetAll
```

Get all systemgroup_systemcmdpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetSystemgroupsystemcmdpolicybinding -Count
```

Get the number of systemgroup_systemcmdpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetSystemgroupsystemcmdpolicybinding -name <string>
```

Get systemgroup_systemcmdpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetSystemgroupsystemcmdpolicybinding -Filter @{ 'name'='<value>' }
```

Get systemgroup_systemcmdpolicy_binding data with a filter.

## PARAMETERS

### -Groupname
Name of the system group.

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
If specified, the count of the systemgroup_systemcmdpolicy_binding object(s) will be returned.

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
Retrieve all systemgroup_systemcmdpolicy_binding object(s).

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
File Name : Invoke-ADCGetSystemgroupsystemcmdpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/system/systemgroup_systemcmdpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

