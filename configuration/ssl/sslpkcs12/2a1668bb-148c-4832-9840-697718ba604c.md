# Invoke-ADCConvertSslpkcs12

## SYNOPSIS
Convert SSL configuration Object.

## SYNTAX

```
Invoke-ADCConvertSslpkcs12 [-Outfile] <String> [[-Import] <Boolean>] [[-Pkcs12file] <String>]
 [[-Des] <Boolean>] [[-Des3] <Boolean>] [[-Aes256] <Boolean>] [[-Export] <Boolean>] [[-Certfile] <String>]
 [[-Keyfile] <String>] [-Password] <String> [[-Pempassphrase] <String>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for pkcs12 resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCConvertSslpkcs12 -outfile <string> -password <string>
```

An example how to convert sslpkcs12 configuration Object(s).

## PARAMETERS

### -Outfile
Name for and, optionally, path to, the output file that contains the certificate and the private key after converting from PKCS#12 to PEM format.
/nsconfig/ssl/ is the default path. 
If importing, the certificate-key pair is stored in PEM format.
If exporting, the certificate-key pair is stored in PKCS#12 format.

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

### -Import
Convert the certificate and private-key from PKCS#12 format to PEM format.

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

### -Pkcs12file
Name for and, optionally, path to, the PKCS#12 file.
If importing, specify the input file name that contains the certificate and the private key in PKCS#12 format.
If exporting, specify the output file name that contains the certificate and the private key after converting from PEM to 
PKCS#12 format.
/nsconfig/ssl/ is the default path. 
During the import operation, if the key is encrypted, you are prompted to enter the pass phrase used for encrypting the key.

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
Encrypt the private key by using the DES algorithm in CBC mode during the import operation.
On the command line, you are prompted to enter the pass phrase.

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
Encrypt the private key by using the Triple-DES algorithm in EDE CBC mode (168-bit key) during the import operation.
On the command line, you are prompted to enter the pass phrase.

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
Encrypt the private key by using the AES algorithm (256-bit key) during the import operation.
On the command line, you are prompted to enter the pass phrase.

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

### -Export
Convert the certificate and private key from PEM format to PKCS#12 format.
On the command line, you are prompted to enter the pass phrase.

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

### -Certfile
Certificate file to be converted from PEM to PKCS#12 format.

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

### -Keyfile
Name of the private key file to be converted from PEM to PKCS#12 format.
If the key file is encrypted, you are prompted to enter the pass phrase used for encrypting the key.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Password
.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 11
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Pempassphrase
.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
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
File Name : Invoke-ADCConvertSslpkcs12
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslpkcs12/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

