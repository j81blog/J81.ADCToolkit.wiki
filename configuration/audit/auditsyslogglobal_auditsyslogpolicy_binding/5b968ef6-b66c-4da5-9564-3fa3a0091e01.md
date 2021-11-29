# Invoke-ADCGetAuditsyslogglobalauditsyslogpolicybinding

## SYNOPSIS
Get Audit configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAuditsyslogglobalauditsyslogpolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetAuditsyslogglobalauditsyslogpolicybinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the auditsyslogpolicy that can be bound to auditsyslogglobal.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAuditsyslogglobalauditsyslogpolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAuditsyslogglobalauditsyslogpolicybinding -GetAll
```

Get all auditsyslogglobal_auditsyslogpolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetAuditsyslogglobalauditsyslogpolicybinding -Count
```

Get the number of auditsyslogglobal_auditsyslogpolicy_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetAuditsyslogglobalauditsyslogpolicybinding -name <string>
```

Get auditsyslogglobal_auditsyslogpolicy_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetAuditsyslogglobalauditsyslogpolicybinding -Filter @{ 'name'='<value>' }
```

Get auditsyslogglobal_auditsyslogpolicy_binding data with a filter.

## PARAMETERS

### -Count
If specified, the count of the auditsyslogglobal_auditsyslogpolicy_binding object(s) will be returned.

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
Retrieve all auditsyslogglobal_auditsyslogpolicy_binding object(s).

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
File Name : Invoke-ADCGetAuditsyslogglobalauditsyslogpolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/audit/auditsyslogglobal_auditsyslogpolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

