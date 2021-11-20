---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version: https://blog.j81.nl
schema: 2.0.0
---

# Invoke-ADCAddVpnurlaction

## SYNOPSIS
Add SSL VPN configuration Object.

## SYNTAX

```
Invoke-ADCAddVpnurlaction [-Name] <String> [-Linkname] <String> [-Actualurl] <String> [[-Vservername] <String>]
 [[-Clientlessaccess] <String>] [[-Comment] <String>] [[-Iconurl] <String>] [[-Ssotype] <String>]
 [[-Applicationtype] <String>] [[-Samlssoprofile] <String>] [-PassThru] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for VPN url action resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddVpnurlaction -name <string> -linkname <string> -actualurl <string>
```

An example how to add vpnurlaction configuration Object(s).

## PARAMETERS

### -Name
Name of the bookmark link.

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

### -Linkname
Description of the bookmark link.
The description appears in the Access Interface.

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

### -Actualurl
Web address for the bookmark link.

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

### -Vservername
Name of the associated vserver to handle selfAuth SSO.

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

### -Clientlessaccess
If clientless access to the resource hosting the link is allowed, also use clientless access for the bookmarked web address in the Secure Client Access based session.
Allows single sign-on and other HTTP processing on NetScaler Gateway for HTTPS resources. 
Possible values = ON, OFF

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: OFF
Accept pipeline input: False
Accept wildcard characters: False
```

### -Comment
Any comments associated with the bookmark link.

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

### -Iconurl
URL to fetch icon file for displaying this resource.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Ssotype
Single sign on type for unified gateway. 
Possible values = unifiedgateway, selfauth, samlauth

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Applicationtype
The type of application this VPN URL represents.
Possible values are CVPN/SaaS/VPN. 
Possible values = CVPN, VPN, SaaS

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Samlssoprofile
Profile to be used for doing SAML SSO.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created vpnurlaction item.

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
File Name : Invoke-ADCAddVpnurlaction
Version   : v2111.1822
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/vpn/vpnurlaction/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

