# Invoke-ADCUnsetLocationparameter

## SYNOPSIS
Unset Basic configuration Object.

## SYNTAX

```
Invoke-ADCUnsetLocationparameter [[-context] <Boolean>] [[-q1label] <Boolean>] [[-q2label] <Boolean>]
 [[-q3label] <Boolean>] [[-q4label] <Boolean>] [[-q5label] <Boolean>] [[-q6label] <Boolean>]
 [[-matchwildcardtoany] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for location parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetLocationparameter
```

An example how to unset locationparameter configuration Object(s).

## PARAMETERS

### -context
Context for describing locations.
In geographic context, qualifier labels are assigned by default in the following sequence: Continent.Country.Region.City.ISP.Organization.
In custom context, the qualifiers labels can have any meaning that you designate. 
Possible values = geographic, custom

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -q1label
Label specifying the meaning of the first qualifier.
Can be specified for custom context only.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -q2label
Label specifying the meaning of the second qualifier.
Can be specified for custom context only.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -q3label
Label specifying the meaning of the third qualifier.
Can be specified for custom context only.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -q4label
Label specifying the meaning of the fourth qualifier.
Can be specified for custom context only.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -q5label
Label specifying the meaning of the fifth qualifier.
Can be specified for custom context only.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -q6label
Label specifying the meaning of the sixth qualifier.
Can be specified for custom context only.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -matchwildcardtoany
Indicates whether wildcard qualifiers should match any other 
qualifier including non-wildcard while evaluating 
location based expressions. 
Possible values: Yes, No, Expression. 
Yes - Wildcard qualifiers match any other qualifiers. 
No - Wildcard qualifiers do not match non-wildcard 
qualifiers, but match other wildcard qualifiers. 
Expression - Wildcard qualifiers in an expression 
match any qualifier in an LDNS location, 
wildcard qualifiers in the LDNS location do not match 
non-wildcard qualifiers in an expression. 
Possible values = YES, NO, Expression

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCUnsetLocationparameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/basic/locationparameter
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

