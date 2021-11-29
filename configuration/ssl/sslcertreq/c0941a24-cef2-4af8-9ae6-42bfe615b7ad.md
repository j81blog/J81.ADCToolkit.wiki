# Invoke-ADCCreateSslcertreq

## SYNOPSIS
Create SSL configuration Object.

## SYNTAX

```
Invoke-ADCCreateSslcertreq [-Reqfile] <String> [[-Keyfile] <String>] [[-Subjectaltname] <String>]
 [[-Fipskeyname] <String>] [[-Keyform] <String>] [[-Pempassphrase] <String>] [-Countryname] <String>
 [-Statename] <String> [-Organizationname] <String> [[-Organizationunitname] <String>]
 [[-Localityname] <String>] [[-Commonname] <String>] [[-Emailaddress] <String>] [[-Challengepassword] <String>]
 [[-Companyname] <String>] [[-Digestmethod] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for certificate request resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCCreateSslcertreq -reqfile <string> -countryname <string> -statename <string> -organizationname <string>
```

An example how to create sslcertreq configuration Object(s).

## PARAMETERS

### -Reqfile
Name for and, optionally, path to the certificate signing request (CSR).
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
Name of and, optionally, path to the private key used to create the certificate signing request, which then becomes part of the certificate-key pair.
The private key can be either an RSA or a DSA key.
The key must be present in the appliance's local storage.
/nsconfig/ssl is the default path.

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
DNS names (this is usually also provided as the Common Name RDN within the Subject field of the main certificate.) 
5.
Directory names (alternative Distinguished Names to that given in the Subject).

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

### -Fipskeyname
Name of the FIPS key used to create the certificate signing request.
FIPS keys are created inside the Hardware Security Module of the FIPS card.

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

### -Countryname
Two letter ISO code for your country.
For example, US for United States.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 8
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Statename
Full name of the state or province where your organization is located. 
Do not abbreviate.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 9
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Organizationname
Name of the organization that will use this certificate.
The organization name (corporation, limited partnership, university, or government agency) must be registered with some authority at the national, state, or city level.
Use the legal name under which the organization is registered. 
Do not abbreviate the organization name and do not use the following characters in the name: 
Angle brackets (\< \>) tilde (~), exclamation mark, at (@), pound (#), zero (0), caret (^), asterisk (*), forward slash (/), square brackets (\[ \]), question mark (?).

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 10
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Organizationunitname
Name of the division or section in the organization that will use the certificate.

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

### -Localityname
Name of the city or town in which your organization's head office is located.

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

### -Commonname
Fully qualified domain name for the company or web site.
The common name must match the name used by DNS servers to do a DNS lookup of your server.
Most browsers use this information for authenticating the server's certificate during the SSL handshake.
If the server name in the URL does not match the common name as given in the server certificate, the browser terminates the SSL handshake or prompts the user with a warning message. 
Do not use wildcard characters, such as asterisk (*) or question mark (?), and do not use an IP address as the common name.
The common name must not contain the protocol specifier \<http://\> or \<https://\>.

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

### -Emailaddress
Contact person's e-mail address.
This address is publically displayed as part of the certificate.
Provide an e-mail address that is monitored by an administrator who can be contacted about the certificate.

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

### -Challengepassword
Pass phrase, embedded in the certificate signing request that is shared only between the client or server requesting the certificate and the SSL certificate issuer (typically the certificate authority).
This pass phrase can be used to authenticate a client or server that is requesting a certificate from the certificate authority.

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

### -Companyname
Additional name for the company or web site.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Digestmethod
Digest algorithm used in creating CSR. 
Possible values = SHA1, SHA256

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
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
File Name : Invoke-ADCCreateSslcertreq
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslcertreq/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

