# Invoke-ADCAddIcaaccessprofile

## SYNOPSIS
Add Ica configuration Object.

## SYNTAX

```
Invoke-ADCAddIcaaccessprofile [-Name] <String> [[-Connectclientlptports] <String>]
 [[-Clientaudioredirection] <String>] [[-Localremotedatasharing] <String>]
 [[-Clientclipboardredirection] <String>] [[-Clientcomportredirection] <String>]
 [[-Clientdriveredirection] <String>] [[-Clientprinterredirection] <String>] [[-Multistream] <String>]
 [[-Clientusbdriveredirection] <String>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for ica accessprofile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddIcaaccessprofile -name <string>
```

An example how to add icaaccessprofile configuration Object(s).

## PARAMETERS

### -Name
Name for the ICA accessprofile.
Must begin with a letter, number, or the underscore character (_), and must contain only letters, numbers, and 
the hyphen (-), period (.) pound (#), space ( ), at (@), equals (=), colon (:), and underscore characters.
Cannot be changed after the ICA accessprofile is added.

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

### -Connectclientlptports
Allow Default access/Disable automatic connection of LPT ports from the client when the user logs on. 
Possible values = DEFAULT, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Clientaudioredirection
Allow Default access/Disable applications hosted on the server to play sounds through a sound device installed on the client computer, also allows or prevents users to record audio input. 
Possible values = DEFAULT, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Localremotedatasharing
Allow Default access/Disable file/data sharing via the Receiver for HTML5. 
Possible values = DEFAULT, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Clientclipboardredirection
Allow Default access/Disable the clipboard on the client device to be mapped to the clipboard on the server. 
Possible values = DEFAULT, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Clientcomportredirection
Allow Default access/Disable COM port redirection to and from the client. 
Possible values = DEFAULT, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Clientdriveredirection
Allow Default access/Disables drive redirection to and from the client. 
Possible values = DEFAULT, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Clientprinterredirection
Allow Default access/Disable client printers to be mapped to a server when a user logs on to a session. 
Possible values = DEFAULT, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Multistream
Allow Default access/Disable the multistream feature for the specified users. 
Possible values = DEFAULT, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Clientusbdriveredirection
Allow Default access/Disable the redirection of USB devices to and from the client. 
Possible values = DEFAULT, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created icaaccessprofile item.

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
File Name : Invoke-ADCAddIcaaccessprofile
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ica/icaaccessprofile/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

