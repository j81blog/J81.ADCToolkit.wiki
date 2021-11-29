# Invoke-ADCGetBotsignature

## SYNOPSIS
Get Bot configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetBotsignature [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetBotsignature [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetBotsignature [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for bot signatures resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetBotsignature
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetBotsignature -GetAll
```

Get all botsignature data.

### EXAMPLE 3
```
Invoke-ADCGetBotsignature -name <string>
```

Get botsignature object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetBotsignature -Filter @{ 'name'='<value>' }
```

Get botsignature data with a filter.

## PARAMETERS

### -Name
Name to assign to the bot signature file object on the Citrix ADC.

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
Retrieve all botsignature object(s).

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
File Name : Invoke-ADCGetBotsignature
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/bot/botsignature/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

