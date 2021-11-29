# Invoke-ADCCreateSslcrl

## SYNOPSIS
Create SSL configuration Object.

## SYNTAX

```
Invoke-ADCCreateSslcrl [-Cacertfile] <String> [-Cakeyfile] <String> [-Indexfile] <String> [[-Revoke] <String>]
 [[-Gencrl] <String>] [[-Password] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Certificate Revocation List resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCCreateSslcrl -cacertfile <string> -cakeyfile <string> -indexfile <string>
```

An example how to create sslcrl configuration Object(s).

## PARAMETERS

### -Cacertfile
Name of and, optionally, path to the CA certificate file. 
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

### -Cakeyfile
Name of and, optionally, path to the CA key file.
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

### -Indexfile
Name of and, optionally, path to the file containing the serial numbers of all the certificates that are revoked.
Revoked certificates are appended to the file.
/nsconfig/ssl/ is the default path.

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

### -Revoke
Name of and, optionally, path to the certificate to be revoked.
/nsconfig/ssl/ is the default path.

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

### -Gencrl
Name of and, optionally, path to the CRL file to be generated.
The list of certificates that have been revoked is obtained from the index file.
/nsconfig/ssl/ is the default path.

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

### -Password
Password to access the CRL in the LDAP repository if access to the LDAP repository is restricted or anonymous access is not allowed.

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
File Name : Invoke-ADCCreateSslcrl
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslcrl/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

