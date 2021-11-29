# Invoke-ADCAddAppfwpolicy

## SYNOPSIS
Add Application Firewall configuration Object.

## SYNTAX

```
Invoke-ADCAddAppfwpolicy [-Name] <String> [-Rule] <String> [-Profilename] <String> [[-Comment] <String>]
 [[-Logaction] <String>] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for application firewall policy resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddAppfwpolicy -name <string> -rule <string> -profilename <string>
```

An example how to add appfwpolicy configuration Object(s).

## PARAMETERS

### -Name
Name for the policy. 
Must begin with a letter, number, or the underscore character \\(_\\), and must contain only letters, numbers, and the hyphen \\(-\\), period \\(.\\) pound \\(\#\\), space \\( \\), at (@), equals \\(=\\), colon \\(:\\), and underscore characters.
Can be changed after the policy is created.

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

### -Rule
Name of the Citrix ADC named rule, or a Citrix ADC expression, that the policy uses to determine whether to filter the connection through the application firewall with the designated profile.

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

### -Profilename
Name of the application firewall profile to use if the policy matches.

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

### -Comment
Any comments to preserve information about the policy for later reference.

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

### -Logaction
Where to log information for connections that match this policy.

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

### -PassThru
Return details about the created appfwpolicy item.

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
File Name : Invoke-ADCAddAppfwpolicy
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/appfw/appfwpolicy/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

