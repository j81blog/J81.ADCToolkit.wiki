# Invoke-ADCGetResponderhtmlpage

## SYNOPSIS
Get Responder configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetResponderhtmlpage [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetResponderhtmlpage [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetResponderhtmlpage [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Responder HTML page resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetResponderhtmlpage
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetResponderhtmlpage -GetAll
```

Get all responderhtmlpage data.

### EXAMPLE 3
```
Invoke-ADCGetResponderhtmlpage -name <string>
```

Get responderhtmlpage object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetResponderhtmlpage -Filter @{ 'name'='<value>' }
```

Get responderhtmlpage data with a filter.

## PARAMETERS

### -Name
Name to assign to the HTML page object on the Citrix ADC.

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
Retrieve all responderhtmlpage object(s).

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
File Name : Invoke-ADCGetResponderhtmlpage
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/responder/responderhtmlpage/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

