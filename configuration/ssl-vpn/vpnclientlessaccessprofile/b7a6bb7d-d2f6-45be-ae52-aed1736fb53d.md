# Invoke-ADCUnsetVpnclientlessaccessprofile

## SYNOPSIS
Unset SSL VPN configuration Object.

## SYNTAX

```
Invoke-ADCUnsetVpnclientlessaccessprofile [[-Profilename] <String>] [[-urlrewritepolicylabel] <Boolean>]
 [[-javascriptrewritepolicylabel] <Boolean>] [[-reqhdrrewritepolicylabel] <Boolean>]
 [[-reshdrrewritepolicylabel] <Boolean>] [[-regexforfindingurlinjavascript] <Boolean>]
 [[-regexforfindingurlincss] <Boolean>] [[-regexforfindingurlinxcomponent] <Boolean>]
 [[-regexforfindingurlinxml] <Boolean>] [[-regexforfindingcustomurls] <Boolean>]
 [[-clientconsumedcookies] <Boolean>] [[-requirepersistentcookie] <Boolean>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for Clientless VPN rewrite profile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUnsetVpnclientlessaccessprofile -profilename <string>
```

An example how to unset vpnclientlessaccessprofile configuration Object(s).

## PARAMETERS

### -Profilename
Name for the Citrix Gateway clientless access profile.
Must begin with an ASCII alphabetic or underscore (_) character, and must consist only of ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Cannot be changed after the profile is created.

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

### -urlrewritepolicylabel
Name of the configured URL rewrite policy label.
If you do not specify a policy label name, then URLs are not rewritten.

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

### -javascriptrewritepolicylabel
Name of the configured JavaScript rewrite policy label.
If you do not specify a policy label name, then JAVA scripts are not rewritten.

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

### -reqhdrrewritepolicylabel
Name of the configured Request rewrite policy label.
If you do not specify a policy label name, then requests are not rewritten.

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

### -reshdrrewritepolicylabel
Name of the configured Response rewrite policy label.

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

### -regexforfindingurlinjavascript
Name of the pattern set that contains the regular expressions, which match the URL in Java script.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -regexforfindingurlincss
Name of the pattern set that contains the regular expressions, which match the URL in the CSS.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -regexforfindingurlinxcomponent
Name of the pattern set that contains the regular expressions, which match the URL in X Component.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -regexforfindingurlinxml
Name of the pattern set that contains the regular expressions, which match the URL in XML.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -regexforfindingcustomurls
Name of the pattern set that contains the regular expressions, which match the URLs in the custom content type other than HTML, CSS, XML, XCOMP, and JavaScript.
The custom content type should be included in the patset ns_cvpn_custom_content_types.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -clientconsumedcookies
Specify the name of the pattern set containing the names of the cookies, which are allowed between the client and the server.
If a pattern set is not specified, Citrix Gateway does not allow any cookies between the client and the server.
A cookie that is not specified in the pattern set is handled by Citrix Gateway on behalf of the client.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -requirepersistentcookie
Specify whether a persistent session cookie is set and accepted for clientless access.
If this parameter is set to ON, COM objects, such as MSOffice, which are invoked by the browser can access the files using clientless access.
Use caution because the persistent cookie is stored on the disk. 
Possible values = ON, OFF

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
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
File Name : Invoke-ADCUnsetVpnclientlessaccessprofile
Version   : v2111.2111
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/vpn/vpnclientlessaccessprofile
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

