# Invoke-ADCAddSslservicegroupsslcertkeybinding

## SYNOPSIS
Add SSL configuration Object.

## SYNTAX

```
Invoke-ADCAddSslservicegroupsslcertkeybinding [-Servicegroupname] <String> [[-Certkeyname] <String>]
 [[-Ca] <Boolean>] [[-Crlcheck] <String>] [[-Snicert] <Boolean>] [[-Ocspcheck] <String>] [-PassThru] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Binding object showing the sslcertkey that can be bound to sslservicegroup.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddSslservicegroupsslcertkeybinding -servicegroupname <string>
```

An example how to add sslservicegroup_sslcertkey_binding configuration Object(s).

## PARAMETERS

### -Servicegroupname
The name of the SSL service to which the SSL policy needs to be bound.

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

### -Certkeyname
The name of the certificate bound to the SSL service group.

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

### -Ca
CA certificate.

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

### -Crlcheck
The state of the CRL check parameter.
(Mandatory/Optional). 
Possible values = Mandatory, Optional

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

### -Snicert
The name of the CertKey.
Use this option to bind Certkey(s) which will be used in SNI processing.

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

### -Ocspcheck
The state of the OCSP check parameter.
(Mandatory/Optional). 
Possible values = Mandatory, Optional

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

### -PassThru
Return details about the created sslservicegroup_sslcertkey_binding item.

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
File Name : Invoke-ADCAddSslservicegroupsslcertkeybinding
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslservicegroup_sslcertkey_binding/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

