# Invoke-ADCGetAuthenticationpolicylabelStats

## SYNOPSIS
Get Authentication statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAuthenticationpolicylabelStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAuthenticationpolicylabelStats [-Labelname <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for authentication policy label resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAuthenticationpolicylabelStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAuthenticationpolicylabelStats -GetAll
```

Get all authenticationpolicylabel data.

### EXAMPLE 3
```
Invoke-ADCGetAuthenticationpolicylabelStats -name <string>
```

Get authenticationpolicylabel object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetAuthenticationpolicylabelStats -Filter @{ 'name'='<value>' }
```

Get authenticationpolicylabel data with a filter.

## PARAMETERS

### -Labelname
Name of the authentication policy label.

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
Retrieve all authenticationpolicylabel object(s).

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
File Name : Invoke-ADCGetAuthenticationpolicylabelStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/authentication/authenticationpolicylabel/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

