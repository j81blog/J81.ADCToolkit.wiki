# Invoke-ADCGetLacp

## SYNOPSIS
Get Network configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetLacp [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetLacp [-Ownernode <Double>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetLacp [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetLacp [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Link aggregation control protocol resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetLacp
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetLacp -GetAll
```

Get all lacp data.

### EXAMPLE 3
```
Invoke-ADCGetLacp -Count
```

Get the number of lacp objects.

### EXAMPLE 4
```
Invoke-ADCGetLacp -name <string>
```

Get lacp object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetLacp -Filter @{ 'name'='<value>' }
```

Get lacp data with a filter.

## PARAMETERS

### -Ownernode
The owner node in a cluster for which we want to set the lacp priority.
Owner node can vary from 0 to 31.
Ownernode value of 254 is used for Cluster.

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
If specified, the count of the lacp object(s) will be returned.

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
Retrieve all lacp object(s).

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
File Name : Invoke-ADCGetLacp
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/network/lacp/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

