# Invoke-ADCConvertSslpkcs8

## SYNOPSIS
Convert SSL configuration Object.

## SYNTAX

```
Invoke-ADCConvertSslpkcs8 [-Pkcs8file] <String> [-Keyfile] <String> [[-Keyform] <String>]
 [[-Password] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for pkcs8 resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCConvertSslpkcs8 -pkcs8file <string> -keyfile <string>
```

An example how to convert sslpkcs8 configuration Object(s).

## PARAMETERS

### -Pkcs8file
Name for and, optionally, path to, the output file where the PKCS#8 format key file is stored.
/nsconfig/ssl/ is the default path.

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

### -Keyfile
Name of and, optionally, path to the input key file to be converted from PEM or DER format to PKCS#8 format.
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

### -Keyform
Format in which the key file is stored on the appliance. 
Possible values = DER, PEM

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

### -Password
Password to assign to the file if the key is encrypted.
Applies only for PEM format files.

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
File Name : Invoke-ADCConvertSslpkcs8
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslpkcs8/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

