# Invoke-ADCCreateSslcert

## SYNOPSIS
Create SSL configuration Object.

## SYNTAX

```
Invoke-ADCCreateSslcert [-Certfile] <String> [-Reqfile] <String> [-Certtype] <String> [[-Keyfile] <String>]
 [[-Keyform] <String>] [[-Pempassphrase] <String>] [[-Days] <Double>] [[-Subjectaltname] <String>]
 [[-Certform] <String>] [[-Cacert] <String>] [[-Cacertform] <String>] [[-Cakey] <String>]
 [[-Cakeyform] <String>] [[-Caserial] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for cerificate resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCCreateSslcert -certfile <string> -reqfile <string> -certtype <string>
```

An example how to create sslcert configuration Object(s).

## PARAMETERS

### -Certfile
Name for and, optionally, path to the generated certificate file.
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

### -Reqfile
Name for and, optionally, path to the certificate-signing request (CSR).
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

### -Certtype
Type of certificate to generate.
Specify one of the following: 
* ROOT_CERT - Self-signed Root-CA certificate.
You must specify the key file name.
The generated Root-CA certificate can be used for signing end-user client or server certificates or to create Intermediate-CA certificates. 
* INTM_CERT - Intermediate-CA certificate. 
* CLNT_CERT - End-user client certificate used for client authentication. 
* SRVR_CERT - SSL server certificate used on SSL servers for end-to-end encryption. 
Possible values = ROOT_CERT, INTM_CERT, CLNT_CERT, SRVR_CERT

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

### -Keyfile
Name for and, optionally, path to the private key.
You can either use an existing RSA or DSA key that you own or create a new private key on the Citrix ADC.
This file is required only when creating a self-signed Root-CA certificate.
The key file is stored in the /nsconfig/ssl directory by default. 
If the input key specified is an encrypted key, you are prompted to enter the PEM pass phrase that was used for encrypting the key.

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

### -Keyform
Format in which the key is stored on the appliance. 
Possible values = DER, PEM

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

### -Pempassphrase
.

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

### -Days
Number of days for which the certificate will be valid, beginning with the time and day (system time) of creation.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Subjectaltname
Subject Alternative Name (SAN) is an extension to X.509 that allows various values to be associated with a security certificate using a subjectAltName field.
These values are called "Subject Alternative Names" (SAN).
Names include: 
1.
Email addresses 
2.
IP addresses 
3.
URIs 
4.
DNS names (This is usually also provided as the Common Name RDN within the Subject field of the main certificate.) 
5.
directory names (alternative Distinguished Names to that given in the Subject).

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

### -Certform
Format in which the certificate is stored on the appliance. 
Possible values = DER, PEM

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

### -Cacert
Name of the CA certificate file that issues and signs the Intermediate-CA certificate or the end-user client and server certificates.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cacertform
Format of the CA certificate. 
Possible values = DER, PEM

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

### -Cakey
Private key, associated with the CA certificate that is used to sign the Intermediate-CA certificate or the end-user client and server certificate.
If the CA key file is password protected, the user is prompted to enter the pass phrase that was used to encrypt the key.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cakeyform
Format for the CA certificate. 
Possible values = DER, PEM

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Caserial
Serial number file maintained for the CA certificate.
This file contains the serial number of the next certificate to be issued or signed by the CA.
If the specified file does not exist, a new file is created, with /nsconfig/ssl/ as the default path.
If you do not specify a proper path for the existing serial file, a new serial file is created.
This might change the certificate serial numbers assigned by the CA certificate to each of the certificates it signs.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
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
File Name : Invoke-ADCCreateSslcert
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslcert/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

