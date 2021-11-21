# Invoke-ADCUpdateVpnalwaysonprofile

## SYNOPSIS
Update SSL VPN configuration Object.

## SYNTAX

```
Invoke-ADCUpdateVpnalwaysonprofile [-Name] <String> [[-Networkaccessonvpnfailure] <String>]
 [[-Clientcontrol] <String>] [[-Locationbasedvpn] <String>] [-PassThru] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for AlwyasON profile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateVpnalwaysonprofile -name <string>
```

An example how to update vpnalwaysonprofile configuration Object(s).

## PARAMETERS

### -Name
name of AlwaysON profile.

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

### -Networkaccessonvpnfailure
Option to block network traffic when tunnel is not established(and the config requires that tunnel be established).
When set to onlyToGateway, the network traffic to and from the client (except Gateway IP) is blocked.
When set to fullAccess, the network traffic is not blocked. 
Possible values = onlyToGateway, fullAccess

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

### -Clientcontrol
Allow/Deny user to log off and connect to another Gateway. 
Possible values = ALLOW, DENY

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

### -Locationbasedvpn
Option to decide if tunnel should be established when in enterprise network.
When locationBasedVPN is remote, client tries to detect if it is located in enterprise network or not and establishes the tunnel if not in enterprise network.
Dns suffixes configured using -add dns suffix- are used to decide if the client is in the enterprise network or not.
If the resolution of the DNS suffix results in private IP, client is said to be in enterprise network.
When set to EveryWhere, the client skips the check to detect if it is on the enterprise network and tries to establish the tunnel. 
Possible values = Remote, Everywhere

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
Return details about the created vpnalwaysonprofile item.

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
File Name : Invoke-ADCUpdateVpnalwaysonprofile
Version   : v2111.2111
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/vpn/vpnalwaysonprofile/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

