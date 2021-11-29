# Invoke-ADCUpdateNshmackey

## SYNOPSIS
Update NS configuration Object.

## SYNTAX

```
Invoke-ADCUpdateNshmackey [-Name] <String> [[-Digest] <String>] [[-Keyvalue] <String>] [[-Comment] <String>]
 [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for HMAC key resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateNshmackey -name <string>
```

An example how to update nshmackey configuration Object(s).

## PARAMETERS

### -Name
Key name.
This follows the same syntax rules as other expression entity names: 
It must begin with an alpha character (A-Z or a-z) or an underscore (_). 
The rest of the characters must be alpha, numeric (0-9) or underscores. 
It cannot be re or xp (reserved for regular and XPath expressions). 
It cannot be an expression reserved word (e.g.
SYS or HTTP). 
It cannot be used for an existing expression object (HTTP callout, patset, dataset, stringmap, or named expression).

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

### -Digest
Digest (hash) function to be used in the HMAC computation. 
Possible values = MD2, MD4, MD5, SHA1, SHA224, SHA256, SHA384, SHA512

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

### -Keyvalue
The hex-encoded key to be used in the HMAC computation.
The key can be any length (up to a Citrix ADC-imposed maximum of 255 bytes).
If the length is less than the digest block size, it will be zero padded up to the block size.
If it is greater than the block size, it will be hashed using the digest function to the block size.
The block size for each digest is: 
MD2 - 16 bytes 
MD4 - 16 bytes 
MD5 - 16 bytes 
SHA1 - 20 bytes 
SHA224 - 28 bytes 
SHA256 - 32 bytes 
SHA384 - 48 bytes 
SHA512 - 64 bytes 
Note that the key will be encrypted when it it is saved 
There is a special key value AUTO which generates a new random key for the specified digest.
This kind of key is 
intended for use cases where the NetScaler both generates and verifies an HMAC on the same data.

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

### -Comment
Comments associated with this encryption key.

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

### -PassThru
Return details about the created nshmackey item.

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
File Name : Invoke-ADCUpdateNshmackey
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ns/nshmackey/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

