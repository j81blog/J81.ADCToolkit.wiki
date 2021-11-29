# Invoke-ADCGetAuthenticationloginschemapolicyStats

## SYNOPSIS
Get Authentication statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAuthenticationloginschemapolicyStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAuthenticationloginschemapolicyStats [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Read/write properties

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAuthenticationloginschemapolicyStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAuthenticationloginschemapolicyStats -GetAll
```

Get all authenticationloginschemapolicy data.

### EXAMPLE 3
```
Invoke-ADCGetAuthenticationloginschemapolicyStats -name <string>
```

Get authenticationloginschemapolicy object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetAuthenticationloginschemapolicyStats -Filter @{ 'name'='<value>' }
```

Get authenticationloginschemapolicy data with a filter.

## PARAMETERS

### -Name
The name of the LoginSchema policy for which statistics will be displayed.
If not given statistics are shown for all policies.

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
Retrieve all authenticationloginschemapolicy object(s).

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
File Name : Invoke-ADCGetAuthenticationloginschemapolicyStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/authentication/authenticationloginschemapolicy/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

