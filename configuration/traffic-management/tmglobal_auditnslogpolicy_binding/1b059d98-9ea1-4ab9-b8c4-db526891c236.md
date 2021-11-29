# Invoke-ADCGetTmglobalauditnslogpolicybinding

## SYNOPSIS
Get Traffic Management configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetTmglobalauditnslogpolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetTmglobalauditnslogpolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the auditnslogpolicy that can be bound to tmglobal.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetTmglobalauditnslogpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetTmglobalauditnslogpolicybinding -GetAll
```

Get all tmglobal_auditnslogpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetTmglobalauditnslogpolicybinding -Count
```

Get the number of tmglobal_auditnslogpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetTmglobalauditnslogpolicybinding -name <string>
```

Get tmglobal_auditnslogpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetTmglobalauditnslogpolicybinding -Filter @{ 'name'='<value>' }
```

Get tmglobal_auditnslogpolicy_binding data with a filter.

## PARAMETERS

### -Count
If specified, the count of the tmglobal_auditnslogpolicy_binding object(s) will be returned.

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
Retrieve all tmglobal_auditnslogpolicy_binding object(s).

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
File Name : Invoke-ADCGetTmglobalauditnslogpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/tm/tmglobal_auditnslogpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

