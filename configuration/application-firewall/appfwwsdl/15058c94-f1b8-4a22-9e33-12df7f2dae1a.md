# Invoke-ADCGetAppfwwsdl

## SYNOPSIS
Get Application Firewall configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAppfwwsdl [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAppfwwsdl [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetAppfwwsdl [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for WSDL file resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAppfwwsdl
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAppfwwsdl -GetAll
```

Get all appfwwsdl data.

### EXAMPLE 3
```
Invoke-ADCGetAppfwwsdl -name <string>
```

Get appfwwsdl object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetAppfwwsdl -Filter @{ 'name'='<value>' }
```

Get appfwwsdl data with a filter.

## PARAMETERS

### -Name
Name of the WSDL file to remove.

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
Retrieve all appfwwsdl object(s).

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
Parameter Sets: Get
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
File Name : Invoke-ADCGetAppfwwsdl
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/appfw/appfwwsdl/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

