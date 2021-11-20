---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCUpdateProtocolhttpband

## SYNOPSIS
Update Protocol configuration Object.

## SYNTAX

```
Invoke-ADCUpdateProtocolhttpband [[-Reqbandsize] <Int32>] [[-Respbandsize] <Int32>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for HTTP request/response band resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateProtocolhttpband
```

An example how to update protocolhttpband configuration Object(s).

## PARAMETERS

### -Reqbandsize
Band size, in bytes, for HTTP request band statistics.
For example, if you specify a band size of 100 bytes, statistics will be maintained and displayed for the following size ranges: 
0 - 99 bytes 
100 - 199 bytes 
200 - 299 bytes and so on.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Respbandsize
Band size, in bytes, for HTTP response band statistics.
For example, if you specify a band size of 100 bytes, statistics will be maintained and displayed for the following size ranges: 
0 - 99 bytes 
100 - 199 bytes 
200 - 299 bytes and so on.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 0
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
File Name : Invoke-ADCUpdateProtocolhttpband
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/protocol/protocolhttpband/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

