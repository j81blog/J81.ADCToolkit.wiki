# Invoke-ADCGetClusterinstanceStats

## SYNOPSIS
Get Cluster statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetClusterinstanceStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetClusterinstanceStats [-Clid <Double>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for cluster instance resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetClusterinstanceStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetClusterinstanceStats -GetAll
```

Get all clusterinstance data.

### EXAMPLE 3
```
Invoke-ADCGetClusterinstanceStats -name <string>
```

Get clusterinstance object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetClusterinstanceStats -Filter @{ 'name'='<value>' }
```

Get clusterinstance data with a filter.

## PARAMETERS

### -Clid
ID of the cluster instance for which to display statistics.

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
Retrieve all clusterinstance object(s).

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
File Name : Invoke-ADCGetClusterinstanceStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/cluster/clusterinstance/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

