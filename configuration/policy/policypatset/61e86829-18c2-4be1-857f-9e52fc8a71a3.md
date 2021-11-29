# Invoke-ADCGetPolicypatset

## SYNOPSIS
Get Policy configuration object(s).

## SYNTAX

### GetAll (Default)
```
Invoke-ADCGetPolicypatset [-Filter <Hashtable>] [-GetAll] [-ViewSummary] [<CommonParameters>]
```

### GetByResource
```
Invoke-ADCGetPolicypatset [-Name <String>] [-Filter <Hashtable>] [<CommonParameters>]
```

### Count
```
Invoke-ADCGetPolicypatset [-Count] [-Filter <Hashtable>] [<CommonParameters>]
```

### Get
```
Invoke-ADCGetPolicypatset [-Filter <Hashtable>] [-ViewSummary] [<CommonParameters>]
```

## DESCRIPTION
Configuration for PAT set resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCGetPolicypatset
```

Get data.

### EXAMPLE 2
```
Invoke-ADCGetPolicypatset -GetAll
```

Get all policypatset data.

### EXAMPLE 3
```
Invoke-ADCGetPolicypatset -Count
```

Get the number of policypatset objects.

### EXAMPLE 4
```
Invoke-ADCGetPolicypatset -name <string>
```

Get policypatset object by specifying for example the name.

### EXAMPLE 5
```
Invoke-ADCGetPolicypatset -Filter @{ 'name'='<value>' }
```

Get policypatset data with a filter.

## PARAMETERS

### -Name
Unique name of the pattern set.
Not case sensitive.
Must begin with an ASCII letter or underscore (_) character and must contain only alphanumeric and underscore characters.
Must not be the name of an existing named expression, pattern set, dataset, string map, or HTTP callout.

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
If specified, the count of the policypatset object(s) will be returned.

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
Retrieve all policypatset object(s).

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
Parameter Sets: GetAll, Get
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
File Name : Invoke-ADCGetPolicypatset
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/policy/policypatset/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

