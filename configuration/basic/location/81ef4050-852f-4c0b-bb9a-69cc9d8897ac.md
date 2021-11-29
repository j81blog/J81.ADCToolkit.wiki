# Invoke-ADCAddLocation

## SYNOPSIS
Add Basic configuration Object.

## SYNTAX

```
Invoke-ADCAddLocation [-Ipfrom] <String> [-Ipto] <String> [-Preferredlocation] <String> [[-Longitude] <Int32>]
 [[-Latitude] <Int32>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for location resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddLocation -ipfrom <string> -ipto <string> -preferredlocation <string>
```

An example how to add location configuration Object(s).

## PARAMETERS

### -Ipfrom
First IP address in the range, in dotted decimal notation.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ipto
Last IP address in the range, in dotted decimal notation.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Preferredlocation
String of qualifiers, in dotted notation, describing the geographical location of the IP address range.
Each qualifier is more specific than the one that precedes it, as in continent.country.region.city.isp.organization.
For example, "NA.US.CA.San Jose.ATT.citrix". 
Note: A qualifier that includes a dot (.) or space ( ) must be enclosed in double quotation marks.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Longitude
Numerical value, in degrees, specifying the longitude of the geographical location of the IP address-range. 
Note: Longitude and latitude parameters are used for selecting a service with the static proximity GSLB method.
If they are not specified, selection is based on the qualifiers specified for the location.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Latitude
Numerical value, in degrees, specifying the latitude of the geographical location of the IP address-range. 
Note: Longitude and latitude parameters are used for selecting a service with the static proximity GSLB method.
If they are not specified, selection is based on the qualifiers specified for the location.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created location item.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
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
File Name : Invoke-ADCAddLocation
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/basic/location/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

