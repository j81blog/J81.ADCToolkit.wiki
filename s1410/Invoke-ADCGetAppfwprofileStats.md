# Invoke-ADCGetAppfwprofileStats

## SYNOPSIS
Get Application Firewall statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetAppfwprofileStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetAppfwprofileStats [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for application firewall profile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetAppfwprofileStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetAppfwprofileStats -GetAll
```

Get all appfwprofile data.

### EXAMPLE 3
```
Invoke-ADCGetAppfwprofileStats -name <string>
```

Get appfwprofile object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetAppfwprofileStats -Filter @{ 'name'='<value>' }
```

Get appfwprofile data with a filter.

## PARAMETERS

### -Name
Name of the application firewall profile.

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
Retrieve all appfwprofile object(s).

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
File Name : Invoke-ADCGetAppfwprofileStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/appfw/appfwprofile/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

