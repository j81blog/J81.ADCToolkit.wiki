# Invoke-ADCGetClusternodebinding

## SYNOPSIS
Get cluster configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetClusternodebinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetClusternodebinding [-Nodeid <Double>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to clusternode.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetClusternodebinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetClusternodebinding -GetAll
```

Get all clusternode_binding data.

### EXAMPLE 3
```
Invoke-ADCGetClusternodebinding -name <string>
```

Get clusternode_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetClusternodebinding -Filter @{ 'name'='<value>' }
```

Get clusternode_binding data with a filter.

## PARAMETERS

### -Nodeid
ID of the cluster node for which to display information.
If an ID is not provided, information about all nodes is shown.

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
Retrieve all clusternode_binding object(s).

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
File Name : Invoke-ADCGetClusternodebinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cluster/clusternode_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

