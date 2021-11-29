# Invoke-ADCGetClusterinstancebinding

## SYNOPSIS
Get cluster configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetClusterinstancebinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetClusterinstancebinding [-Clid <Double>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to clusterinstance.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetClusterinstancebinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetClusterinstancebinding -GetAll
```

Get all clusterinstance_binding data.

### EXAMPLE 3
```
Invoke-ADCGetClusterinstancebinding -name <string>
```

Get clusterinstance_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetClusterinstancebinding -Filter @{ 'name'='<value>' }
```

Get clusterinstance_binding data with a filter.

## PARAMETERS

### -Clid
Unique number that identifies the cluster.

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
Retrieve all clusterinstance_binding object(s).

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
File Name : Invoke-ADCGetClusterinstancebinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cluster/clusterinstance_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

