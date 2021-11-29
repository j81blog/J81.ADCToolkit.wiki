# Invoke-ADCGetRouterdynamicrouting

## SYNOPSIS
Get Router configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetRouterdynamicrouting [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByArgument
```
Invoke-ADCGetRouterdynamicrouting [-Commandstring <String>] [-Nodeid <Double>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetRouterdynamicrouting [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Configuration for dynamic routing config resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetRouterdynamicrouting
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetRouterdynamicrouting -GetAll
```

Get all routerdynamicrouting data.

### EXAMPLE 3
```
Invoke-ADCGetRouterdynamicrouting -Count
```

Get the number of routerdynamicrouting objects.

### EXAMPLE 4
```
Invoke-ADCGetRouterdynamicrouting -name <string>
```

Get routerdynamicrouting object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetRouterdynamicrouting -Filter @{ 'name'='<value>' }
```

Get routerdynamicrouting data with a filter.

## PARAMETERS

### -Commandstring
command to be executed.

```yaml
Type: String
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Nodeid
Unique number that identifies the cluster node.

```yaml
Type: Double
Parameter Sets: GetByArgument
Aliases:

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Count
If specified, the count of the routerdynamicrouting object(s) will be returned.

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
Retrieve all routerdynamicrouting object(s).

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
File Name : Invoke-ADCGetRouterdynamicrouting
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/router/routerdynamicrouting/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

