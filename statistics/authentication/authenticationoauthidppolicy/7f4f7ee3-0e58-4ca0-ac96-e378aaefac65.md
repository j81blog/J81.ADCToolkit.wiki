# Invoke-ADCGetAuthenticationoauthidppolicyStats

## SYNOPSIS
Get Authentication statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAuthenticationoauthidppolicyStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAuthenticationoauthidppolicyStats [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for AAA OAuth IdentityProvider (IdP) policy resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAuthenticationoauthidppolicyStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAuthenticationoauthidppolicyStats -GetAll
```

Get all authenticationoauthidppolicy data.

### EXAMPLE 3
```
Invoke-ADCGetAuthenticationoauthidppolicyStats -name <string>
```

Get authenticationoauthidppolicy object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetAuthenticationoauthidppolicyStats -Filter @{ 'name'='<value>' }
```

Get authenticationoauthidppolicy data with a filter.

## PARAMETERS

### -Name
The name of the OAuth Identity Provider (IdP) policy for which statistics will be displayed.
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
Retrieve all authenticationoauthidppolicy object(s).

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
File Name : Invoke-ADCGetAuthenticationoauthidppolicyStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/authentication/authenticationoauthidppolicy/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

