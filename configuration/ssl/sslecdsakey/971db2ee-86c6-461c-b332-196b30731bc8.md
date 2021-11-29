# Invoke-ADCCreateSslecdsakey

## SYNOPSIS
Create SSL configuration Object.

## SYNTAX

```
Invoke-ADCCreateSslecdsakey [-Keyfile] <String> [-Curve] <String> [[-Keyform] <String>] [[-Des] <Boolean>]
 [[-Des3] <Boolean>] [[-Aes256] <Boolean>] [[-Password] <String>] [[-Pkcs8] <Boolean>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for ecdsa key resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCCreateSslecdsakey -keyfile <string> -curve <string>
```

An example how to create sslecdsakey configuration Object(s).

## PARAMETERS

### -Keyfile
Name for and, optionally, path to the ECDSA key file.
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

### -Curve
Curve id to generate ECDSA key.
Only P_256 and P_384 are supported. 
Possible values = P_256, P_384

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
Format in which the ECDSA key file is stored on the appliance. 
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

### -Des
Encrypt the generated ECDSA key by using the DES algorithm.
On the command line, you are prompted to enter the pass phrase (password) that is used to encrypt the key.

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

### -Des3
Encrypt the generated ECDSA key by using the Triple-DES algorithm.
On the command line, you are prompted to enter the pass phrase (password) that is used to encrypt the key.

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

### -Aes256
Encrypt the generated ECDSA key by using the AES algorithm.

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

### -Password
Pass phrase to use for encryption if DES or DES3 option is selected.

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

### -Pkcs8
Create the private key in PKCS#8 format.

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
File Name : Invoke-ADCCreateSslecdsakey
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslecdsakey/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

