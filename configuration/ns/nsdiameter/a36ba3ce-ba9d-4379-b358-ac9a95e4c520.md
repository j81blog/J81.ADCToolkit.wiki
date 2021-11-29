# Invoke-ADCGetNsdiameter

## SYNOPSIS
Get NS configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetNsdiameter [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetNsdiameter [-Ownernode <Double>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetNsdiameter [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetNsdiameter [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Diameter Parameters resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetNsdiameter
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetNsdiameter -GetAll
```

Get all nsdiameter data.

### EXAMPLE 3
```
Invoke-ADCGetNsdiameter -Count
```

Get the number of nsdiameter objects.

### EXAMPLE 4
```
Invoke-ADCGetNsdiameter -name <string>
```

Get nsdiameter object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetNsdiameter -Filter @{ 'name'='<value>' }
```

Get nsdiameter data with a filter.

## PARAMETERS

### -Ownernode
ID of the cluster node for which the diameter id is set, can be configured only through CLIP.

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
If specified, the count of the nsdiameter object(s) will be returned.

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
Retrieve all nsdiameter object(s).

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
File Name : Invoke-ADCGetNsdiameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nsdiameter/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

