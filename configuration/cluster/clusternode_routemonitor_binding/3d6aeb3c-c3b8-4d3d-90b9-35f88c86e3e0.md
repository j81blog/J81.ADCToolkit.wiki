# Invoke-ADCGetClusternoderoutemonitorbinding

## SYNOPSIS
Get cluster configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetClusternoderoutemonitorbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetClusternoderoutemonitorbinding [-Nodeid <Double>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetClusternoderoutemonitorbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the routemonitor that can be bound to clusternode.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetClusternoderoutemonitorbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetClusternoderoutemonitorbinding -GetAll
```

Get all clusternode_routemonitor_binding data.

### EXAMPLE 3
```
Invoke-ADCGetClusternoderoutemonitorbinding -Count
```

Get the number of clusternode_routemonitor_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetClusternoderoutemonitorbinding -name <string>
```

Get clusternode_routemonitor_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetClusternoderoutemonitorbinding -Filter @{ 'name'='<value>' }
```

Get clusternode_routemonitor_binding data with a filter.

## PARAMETERS

### -Nodeid
A number that uniquely identifies the cluster node.
.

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
If specified, the count of the clusternode_routemonitor_binding object(s) will be returned.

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
Retrieve all clusternode_routemonitor_binding object(s).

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
File Name : Invoke-ADCGetClusternoderoutemonitorbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cluster/clusternode_routemonitor_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

