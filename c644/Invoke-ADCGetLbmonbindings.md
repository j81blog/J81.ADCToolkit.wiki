# Invoke-ADCGetLbmonbindings

## SYNOPSIS
Get Load Balancing configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetLbmonbindings [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetLbmonbindings [-Monitorname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetLbmonbindings [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for monitro bindings resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetLbmonbindings
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetLbmonbindings -GetAll
```

Get all lbmonbindings data.

### EXAMPLE 3
```
Invoke-ADCGetLbmonbindings -Count
```

Get the number of lbmonbindings objects.

### EXAMPLE 4
```
Invoke-ADCGetLbmonbindings -name <string>
```

Get lbmonbindings object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetLbmonbindings -Filter @{ 'name'='<value>' }
```

Get lbmonbindings data with a filter.

## PARAMETERS

### -Monitorname
The name of the monitor.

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
Retrieve all lbmonbindings object(s).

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
File Name : Invoke-ADCGetLbmonbindings
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lb/lbmonbindings/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

