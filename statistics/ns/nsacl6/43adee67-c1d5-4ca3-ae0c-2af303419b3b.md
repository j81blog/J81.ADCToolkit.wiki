# Invoke-ADCGetNsacl6Stats

## SYNOPSIS
Get NS statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetNsacl6Stats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetNsacl6Stats [-Acl6name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for ACL6 entry resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetNsacl6Stats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetNsacl6Stats -GetAll
```

Get all nsacl6 data.

### EXAMPLE 3
```
Invoke-ADCGetNsacl6Stats -name <string>
```

Get nsacl6 object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetNsacl6Stats -Filter @{ 'name'='<value>' }
```

Get nsacl6 data with a filter.

## PARAMETERS

### -Acl6name
Name of the ACL6 rule whose statistics you want the Citrix ADC to display.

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
Retrieve all nsacl6 object(s).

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
File Name : Invoke-ADCGetNsacl6Stats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/ns/nsacl6/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

