---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Connect-ADCHANodes

## SYNOPSIS
Establish a session with (all) Citrix ADCs in a HA configuration

## SYNTAX

```
Connect-ADCHANodes [[-ManagementURL] <Uri>] [-Credential] <PSCredential> [-DisplayConsoleText]
 [[-Timeout] <Int32>] [-PassThru] [<CommonParameters>]
```

## DESCRIPTION
Establish a session with (all) Citrix ADCs in a HA configuration

## EXAMPLES

### EXAMPLE 1
```
Connect-ADCNode -ManagementURL https://citrixacd.domain.local -Credential (Get-Credential)
```

## PARAMETERS

### -ManagementURL
The URL to connect to, E.g.
"https://citrixadc.domain.local"

```yaml
Type: Uri
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: (Read-Host -Prompt "Enter the Citrix ADC Management URL. E.g. https://citrixacd.domain.local")
Accept pipeline input: False
Accept wildcard characters: False
```

### -Credential
The credential to authenticate to the ADC with

```yaml
Type: PSCredential
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: (Get-Credential -Message "Enter username and password for the Citrix ADC`r`nE.g. nsroot / P@ssw0rd" )
Accept pipeline input: False
Accept wildcard characters: False
```

### -DisplayConsoleText
The command will display text during each step when specified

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

### -Timeout
Timeout in seconds for session object

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 900
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return the ADC session object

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Connect-ADCHANodes
Version   : v2111.1520
Author    : John Billekens
Requires  : PowerShell v5.1 and up
            ADC 11.x and up

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

