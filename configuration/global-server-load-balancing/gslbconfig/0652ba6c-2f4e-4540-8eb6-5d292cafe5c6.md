# Invoke-ADCSyncGslbconfig

## SYNOPSIS
Sync Global Server Load Balancing configuration Object.

## SYNTAX

```
Invoke-ADCSyncGslbconfig [[-Preview] <Boolean>] [[-Debugoutput] <Boolean>] [[-Forcesync] <String>]
 [[-Nowarn] <Boolean>] [[-Saveconfig] <Boolean>] [[-Command] <String>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for gslb config resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCSyncGslbconfig
```

An example how to sync gslbconfig configuration Object(s).

## PARAMETERS

### -Preview
Do not synchronize the GSLB sites, but display the commands that would be applied on the slave node upon synchronization.
Mutually exclusive with the Save Configuration option.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Debugoutput
Generate verbose output when synchronizing the GSLB sites.
The Debug option generates more verbose output than the sync gslb config command in which the option is not used, and is useful for analyzing synchronization issues. 
NOTE: The Nitro parameter 'debug' cannot be used as a PowerShell parameter, therefore an alternative Parameter name was chosen.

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

### -Forcesync
Force synchronization of the specified site even if a dependent configuration on the remote site is preventing synchronization or if one or more GSLB entities on the remote site have the same name but are of a different type.
You can specify either the name of the remote site that you want to synchronize with the local site, or you can specify All Sites in the configuration utility (the string all-sites in the CLI).
If you specify All Sites, all the sites in the GSLB setup are synchronized with the site on the master node. 
Note: If you select the Force Sync option, the synchronization starts without displaying the commands that are going to be executed.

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

### -Nowarn
Suppress the warning and the confirmation prompt that are displayed before site synchronization begins.
This option can be used in automation scripts that must not be interrupted by a prompt.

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

### -Saveconfig
Save the configuration on all the nodes participating in the synchronization process, automatically.
The master saves its configuration immediately before synchronization begins.
Slave nodes save their configurations after the process of synchronization is complete.
A slave node saves its configuration only if the configuration difference was successfully applied to it.
Mutually exclusive with the Preview option.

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

### -Command
Run the specified command on the master node and then on all the slave nodes.
You cannot use this option with the force sync and preview options.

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
File Name : Invoke-ADCSyncGslbconfig
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/gslb/gslbconfig/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

