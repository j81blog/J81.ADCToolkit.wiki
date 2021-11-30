# Invoke-ADCUnsetAuthenticationepaaction

## SYNOPSIS
Unset Authentication configuration Object.

## SYNTAX

```
Invoke-ADCUnsetAuthenticationepaaction [[-Name] <String>] [[-killprocess] <Boolean>] [[-deletefiles] <Boolean>]
 [[-defaultepagroup] <Boolean>] [[-quarantinegroup] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for epa action resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetAuthenticationepaaction -name <string>
```

An example how to unset authenticationepaaction configuration Object(s).

## PARAMETERS

### -Name
Name for the epa action.
Must begin with a 
letter, number, or the underscore character (_), and must consist 
only of letters, numbers, and the hyphen (-), period (.) pound 
(#), space ( ), at (@), equals (=), colon (:), and underscore 
characters.
Cannot be changed after epa action is created.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -killprocess
String specifying the name of a process to be terminated by the endpoint analysis (EPA) tool.
Multiple processes to be delimited by comma.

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

### -deletefiles
String specifying the path(s) and name(s) of the files to be deleted by the endpoint analysis (EPA) tool.
Multiple files to be delimited by comma.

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

### -defaultepagroup
This is the default group that is chosen when the EPA check succeeds.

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

### -quarantinegroup
This is the quarantine group that is chosen when the EPA check fails 
if configured.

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
File Name : Invoke-ADCUnsetAuthenticationepaaction
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/authentication/authenticationepaaction
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

