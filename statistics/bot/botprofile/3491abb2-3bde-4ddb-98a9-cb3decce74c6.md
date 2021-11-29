# Invoke-ADCGetBotprofileStats

## SYNOPSIS
Get Bot statistics object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetBotprofileStats [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetBotprofileStats [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Statistics for Bot profile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetBotprofileStats
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetBotprofileStats -GetAll
```

Get all botprofile data.

### EXAMPLE 3
```
Invoke-ADCGetBotprofileStats -name <string>
```

Get botprofile object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetBotprofileStats -Filter @{ 'name'='<value>' }
```

Get botprofile data with a filter.

## PARAMETERS

### -Name
Name of the bot profile.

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
Retrieve all botprofile object(s).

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
File Name : Invoke-ADCGetBotprofileStats
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/statistics/bot/botprofile/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

