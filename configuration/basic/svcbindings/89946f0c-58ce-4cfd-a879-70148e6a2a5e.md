# Invoke-ADCGetSvcbindings

## SYNOPSIS
Get Basic configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetSvcbindings [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetSvcbindings [-Servicename <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetSvcbindings [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for service bindings resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetSvcbindings
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetSvcbindings -GetAll
```

Get all svcbindings data.

### EXAMPLE 3
```
Invoke-ADCGetSvcbindings -Count
```

Get the number of svcbindings objects.

### EXAMPLE 4
```
Invoke-ADCGetSvcbindings -name <string>
```

Get svcbindings object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetSvcbindings -Filter @{ 'name'='<value>' }
```

Get svcbindings data with a filter.

## PARAMETERS

### -Servicename
The name of the service.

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
Retrieve all svcbindings object(s).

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
File Name : Invoke-ADCGetSvcbindings
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/basic/svcbindings/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

