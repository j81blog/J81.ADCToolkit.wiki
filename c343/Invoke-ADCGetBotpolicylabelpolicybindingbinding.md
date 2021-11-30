# Invoke-ADCGetBotpolicylabelpolicybindingbinding

## SYNOPSIS
Get Bot configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetBotpolicylabelpolicybindingbinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetBotpolicylabelpolicybindingbinding [-Labelname <String>] [-Filter <Hashtable>]
 [<CommonParameters>]
```

### Count
```
Invoke-ADCGetBotpolicylabelpolicybindingbinding [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the policybinding that can be bound to botpolicylabel.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetBotpolicylabelpolicybindingbinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetBotpolicylabelpolicybindingbinding -GetAll
```

Get all botpolicylabel_policybinding_binding data.

### EXAMPLE 3
```
Invoke-ADCGetBotpolicylabelpolicybindingbinding -Count
```

Get the number of botpolicylabel_policybinding_binding objects.

### EXAMPLE 4
```
Invoke-ADCGetBotpolicylabelpolicybindingbinding -name <string>
```

Get botpolicylabel_policybinding_binding object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetBotpolicylabelpolicybindingbinding -Filter @{ 'name'='<value>' }
```

Get botpolicylabel_policybinding_binding data with a filter.

## PARAMETERS

### -Labelname
Name of the bot policy label to which to bind the policy.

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

### -Count
If specified, the count of the botpolicylabel_policybinding_binding object(s) will be returned.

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
Retrieve all botpolicylabel_policybinding_binding object(s).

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
File Name : Invoke-ADCGetBotpolicylabelpolicybindingbinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/bot/botpolicylabel_policybinding_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

