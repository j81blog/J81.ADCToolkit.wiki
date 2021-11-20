---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCGetAaauserauditnslogpolicybinding

## SYNOPSIS
Get AAA configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAaauserauditnslogpolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAaauserauditnslogpolicybinding [-Username <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetAaauserauditnslogpolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the auditnslogpolicy that can be bound to aaauser.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAaauserauditnslogpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAaauserauditnslogpolicybinding -GetAll
```

Get all aaauser_auditnslogpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetAaauserauditnslogpolicybinding -Count
```

Get the number of aaauser_auditnslogpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetAaauserauditnslogpolicybinding -name <string>
```

Get aaauser_auditnslogpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetAaauserauditnslogpolicybinding -Filter @{ 'name'='<value>' }
```

Get aaauser_auditnslogpolicy_binding data with a filter.

## PARAMETERS

### -Username
User account to which to bind the policy.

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
If specified, the count of the aaauser_auditnslogpolicy_binding object(s) will be returned.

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
Retrieve all aaauser_auditnslogpolicy_binding object(s).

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
File Name : Invoke-ADCGetAaauserauditnslogpolicybinding
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/aaa/aaauser_auditnslogpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

