# Invoke-ADCGetNsservicefunction

## SYNOPSIS
Get NS configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetNsservicefunction [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetNsservicefunction [-Servicefunctionname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetNsservicefunction [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetNsservicefunction [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for service Function resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetNsservicefunction
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetNsservicefunction -GetAll
```

Get all nsservicefunction data.

### EXAMPLE 3
```
Invoke-ADCGetNsservicefunction -Count
```

Get the number of nsservicefunction objects.

### EXAMPLE 4
```
Invoke-ADCGetNsservicefunction -name <string>
```

Get nsservicefunction object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetNsservicefunction -Filter @{ 'name'='<value>' }
```

Get nsservicefunction data with a filter.

## PARAMETERS

### -Servicefunctionname
Name of the service function to be created.
Leading character must be a number or letter.
Other characters allowed, after the first character, are @ _ - .
(period) : (colon) # and space ( ).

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
If specified, the count of the nsservicefunction object(s) will be returned.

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
Retrieve all nsservicefunction object(s).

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

### -ViewSummary
When specified, only a summary of information is returned.

```yaml
Type: SwitchParameter
Parameter Sets: GetAll, Get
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
File Name : Invoke-ADCGetNsservicefunction
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nsservicefunction/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

