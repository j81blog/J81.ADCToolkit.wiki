# Invoke-ADCGetRewritepolicybinding

## SYNOPSIS
Get Rewrite configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetRewritepolicybinding [-Filter <Hashtable>] [-GetAll] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetRewritepolicybinding [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

## DESCRIPTION
Binding object which returns the resources bound to rewritepolicy.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetRewritepolicybinding
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetRewritepolicybinding -GetAll
```

Get all rewritepolicy_binding data.

### EXAMPLE 3
```
Invoke-ADCGetRewritepolicybinding -name <string>
```

Get rewritepolicy_binding object by specifying for example the name.

### EXAMPLE 4
```
Invoke-ADCGetRewritepolicybinding -Filter @{ 'name'='<value>' }
```

Get rewritepolicy_binding data with a filter.

## PARAMETERS

### -Name
Name of the rewrite policy.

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
Retrieve all rewritepolicy_binding object(s).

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
File Name : Invoke-ADCGetRewritepolicybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/rewrite/rewritepolicy_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

