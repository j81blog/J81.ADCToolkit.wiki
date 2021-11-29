# Invoke-ADCImportSslfipskey

## SYNOPSIS
Import SSL configuration Object.

## SYNTAX

```
Invoke-ADCImportSslfipskey [-Fipskeyname] <String> [-Key] <String> [[-Inform] <String>]
 [[-Wrapkeyname] <String>] [[-Initalizationvector] <String>] [[-Exponent] <String>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for FIPS key resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCImportSslfipskey -fipskeyname <string> -key <string>
```

An example how to import sslfipskey configuration Object(s).

## PARAMETERS

### -Fipskeyname
Name for the FIPS key.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Cannot be changed after the FIPS key is created.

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

### -Key
Name of and, optionally, path to the key file to be imported. 
/nsconfig/ssl/ is the default path.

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

### -Inform
Input format of the key file.
Available formats are: 
SIM - Secure Information Management; select when importing a FIPS key.
If the external FIPS key is encrypted, first decrypt it, and then import it. 
PEM - Privacy Enhanced Mail; select when importing a non-FIPS key. 
Possible values = SIM, DER, PEM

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

### -Wrapkeyname
Name of the wrap key to use for importing the key.
Required for importing a non-FIPS key.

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

### -Initalizationvector
Initialization Vector (IV) to use for importing the key.
Required for importing a non-FIPS key. 
NOTE: The Nitro parameter 'iv' cannot be used as a PowerShell parameter, therefore an alternative Parameter name was chosen.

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

### -Exponent
Exponent value for the FIPS key to be created.
Available values function as follows: 
3=3 (hexadecimal) 
F4=10001 (hexadecimal). 
Possible values = 3, F4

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
File Name : Invoke-ADCImportSslfipskey
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslfipskey/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

