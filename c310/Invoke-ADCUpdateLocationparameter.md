# Invoke-ADCUpdateLocationparameter

## SYNOPSIS
Update Basic configuration Object.

## SYNTAX

```
Invoke-ADCUpdateLocationparameter [[-Context] <String>] [[-Q1label] <String>] [[-Q2label] <String>]
 [[-Q3label] <String>] [[-Q4label] <String>] [[-Q5label] <String>] [[-Q6label] <String>]
 [[-Matchwildcardtoany] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for location parameter resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateLocationparameter
```

An example how to update locationparameter configuration Object(s).

## PARAMETERS

### -Context
Context for describing locations.
In geographic context, qualifier labels are assigned by default in the following sequence: Continent.Country.Region.City.ISP.Organization.
In custom context, the qualifiers labels can have any meaning that you designate. 
Possible values = geographic, custom

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Q1label
Label specifying the meaning of the first qualifier.
Can be specified for custom context only.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Q2label
Label specifying the meaning of the second qualifier.
Can be specified for custom context only.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Q3label
Label specifying the meaning of the third qualifier.
Can be specified for custom context only.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Q4label
Label specifying the meaning of the fourth qualifier.
Can be specified for custom context only.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Q5label
Label specifying the meaning of the fifth qualifier.
Can be specified for custom context only.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Q6label
Label specifying the meaning of the sixth qualifier.
Can be specified for custom context only.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Matchwildcardtoany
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
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: None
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
File Name : Invoke-ADCUpdateLocationparameter
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/basic/locationparameter/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

