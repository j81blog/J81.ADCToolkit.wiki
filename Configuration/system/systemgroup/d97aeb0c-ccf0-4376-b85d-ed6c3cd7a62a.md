---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCUpdateSystemgroup

## SYNOPSIS
Update System configuration Object.

## SYNTAX

```
Invoke-ADCUpdateSystemgroup [-Groupname] <String> [[-Promptstring] <String>] [[-Timeout] <Double>]
 [[-Allowedmanagementinterface] <String[]>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for system group resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateSystemgroup -groupname <string>
```

An example how to update systemgroup configuration Object(s).

## PARAMETERS

### -Groupname
Name for the group.
Must begin with a letter, number, hash(#) or the underscore (_) character, and must contain only alphanumeric, hyphen (-), period (.), hash (#), space ( ), at (@), equal (=), colon (:), and underscore characters.
Cannot be changed after the group is created. 
CLI Users: If the name includes one or more spaces, enclose the name in double or single quotation marks (for example, "my group" or 'my group').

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

### -Promptstring
String to display at the command-line prompt.
Can consist of letters, numbers, hyphen (-), period (.), hash (#), space ( ), at (@), equal (=), colon (:), underscore (_), and the following variables: 
* %u - Will be replaced by the user name. 
* %h - Will be replaced by the hostname of the Citrix ADC. 
* %t - Will be replaced by the current time in 12-hour format. 
* %T - Will be replaced by the current time in 24-hour format. 
* %d - Will be replaced by the current date. 
* %s - Will be replaced by the state of the Citrix ADC. 
Note: The 63-character limit for the length of the string does not apply to the characters that replace the variables.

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

### -Timeout
CLI session inactivity timeout, in seconds.
If Restrictedtimeout argument of system parameter is enabled, Timeout can have values in the range \[300-86400\] seconds.If Restrictedtimeout argument of system parameter is disabled, Timeout can have values in the range \[0, 10-100000000\] seconds.
Default value is 900 seconds.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Allowedmanagementinterface
Allowed Management interfaces of the system users in the group.
By default allowed from both API and CLI interfaces.
If management interface for a group is set to API, then all users under this group will not allowed to access NS through CLI.
GUI interface will come under API interface. 
Possible values = CLI, API

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created systemgroup item.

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
File Name : Invoke-ADCUpdateSystemgroup
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/system/systemgroup/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

