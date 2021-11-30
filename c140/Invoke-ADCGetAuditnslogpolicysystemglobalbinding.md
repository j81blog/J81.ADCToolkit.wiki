# Invoke-ADCGetAuditnslogpolicysystemglobalbinding

## SYNOPSIS
Get Audit configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAuditnslogpolicysystemglobalbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAuditnslogpolicysystemglobalbinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetAuditnslogpolicysystemglobalbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the systemglobal that can be bound to auditnslogpolicy.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAuditnslogpolicysystemglobalbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAuditnslogpolicysystemglobalbinding -GetAll
```

Get all auditnslogpolicy_systemglobal_binding data.

### EXAMPLE 3
```
Invoke-ADCGetAuditnslogpolicysystemglobalbinding -Count
```

Get the number of auditnslogpolicy_systemglobal_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetAuditnslogpolicysystemglobalbinding -name <string>
```

Get auditnslogpolicy_systemglobal_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetAuditnslogpolicysystemglobalbinding -Filter @{ 'name'='<value>' }
```

Get auditnslogpolicy_systemglobal_binding data with a filter.

## PARAMETERS

### -Name
Name of the policy.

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
If specified, the count of the auditnslogpolicy_systemglobal_binding object(s) will be returned.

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
Retrieve all auditnslogpolicy_systemglobal_binding object(s).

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
File Name : Invoke-ADCGetAuditnslogpolicysystemglobalbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/audit/auditnslogpolicy_systemglobal_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

