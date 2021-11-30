# Invoke-ADCAddRdpclientprofile

## SYNOPSIS
Add Rdp configuration Object.

## SYNTAX

```
Invoke-ADCAddRdpclientprofile [-Name] <String> [[-Rdpurloverride] <String>] [[-Redirectclipboard] <String>]
 [[-Redirectdrives] <String>] [[-Redirectprinters] <String>] [[-Redirectcomports] <String>]
 [[-Redirectpnpdevices] <String>] [[-Keyboardhook] <String>] [[-Audiocapturemode] <String>]
 [[-Videoplaybackmode] <String>] [[-Multimonitorsupport] <String>] [[-Rdpcookievalidity] <Double>]
 [[-Addusernameinrdpfile] <String>] [[-Rdpfilename] <String>] [[-Rdphost] <String>] [[-Rdplistener] <String>]
 [[-Rdpcustomparams] <String>] [[-Psk] <String>] [[-Randomizerdpfilename] <String>]
 [[-Rdplinkattribute] <String>] [[-Rdpvalidateclientip] <String>] [-PassThru] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for RDP clientprofile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddRdpclientprofile -name <string>
```

An example how to add rdpclientprofile configuration Object(s).

## PARAMETERS

### -Name
The name of the rdp profile.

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

### -Rdpurloverride
This setting determines whether the RDP parameters supplied in the vpn url override those specified in the RDP profile. 
Possible values = ENABLE, DISABLE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: ENABLE
Accept pipeline input: False
Accept wildcard characters: False
```

### -Redirectclipboard
This setting corresponds to the Clipboard check box on the Local Resources tab under Options in RDC. 
Possible values = ENABLE, DISABLE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: ENABLE
Accept pipeline input: False
Accept wildcard characters: False
```

### -Redirectdrives
This setting corresponds to the selections for Drives under More on the Local Resources tab under Options in RDC. 
Possible values = ENABLE, DISABLE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: DISABLE
Accept pipeline input: False
Accept wildcard characters: False
```

### -Redirectprinters
This setting corresponds to the selection in the Printers check box on the Local Resources tab under Options in RDC. 
Possible values = ENABLE, DISABLE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: ENABLE
Accept pipeline input: False
Accept wildcard characters: False
```

### -Redirectcomports
This setting corresponds to the selections for comports under More on the Local Resources tab under Options in RDC. 
Possible values = ENABLE, DISABLE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: DISABLE
Accept pipeline input: False
Accept wildcard characters: False
```

### -Redirectpnpdevices
This setting corresponds to the selections for pnpdevices under More on the Local Resources tab under Options in RDC. 
Possible values = ENABLE, DISABLE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: DISABLE
Accept pipeline input: False
Accept wildcard characters: False
```

### -Keyboardhook
This setting corresponds to the selection in the Keyboard drop-down list on the Local Resources tab under Options in RDC. 
Possible values = OnLocal, OnRemote, InFullScreenMode

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: InFullScreenMode
Accept pipeline input: False
Accept wildcard characters: False
```

### -Audiocapturemode
This setting corresponds to the selections in the Remote audio area on the Local Resources tab under Options in RDC. 
Possible values = ENABLE, DISABLE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: DISABLE
Accept pipeline input: False
Accept wildcard characters: False
```

### -Videoplaybackmode
This setting determines if Remote Desktop Connection (RDC) will use RDP efficient multimedia streaming for video playback. 
Possible values = ENABLE, DISABLE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: ENABLE
Accept pipeline input: False
Accept wildcard characters: False
```

### -Multimonitorsupport
Enable/Disable Multiple Monitor Support for Remote Desktop Connection (RDC). 
Possible values = ENABLE, DISABLE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: ENABLE
Accept pipeline input: False
Accept wildcard characters: False
```

### -Rdpcookievalidity
RDP cookie validity period.
RDP cookie validity time is applicable for new connection and also for any re-connection that might happen, mostly due to network disruption or during fail-over.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: 60
Accept pipeline input: False
Accept wildcard characters: False
```

### -Addusernameinrdpfile
Add username in rdp file. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: NO
Accept pipeline input: False
Accept wildcard characters: False
```

### -Rdpfilename
RDP file name to be sent to End User.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Rdphost
Fully-qualified domain name (FQDN) of the RDP Listener.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Rdplistener
IP address (or) Fully-qualified domain name(FQDN) of the RDP Listener with the port in the format IP:Port (or) FQDN:Port.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Rdpcustomparams
Option for RDP custom parameters settings (if any).
Custom params needs to be separated by ';'.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Psk
Pre shared key value.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 19
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Randomizerdpfilename
Will generate unique filename everytime rdp file is downloaded by appending output of time() function in the format \<rdpfileName\>_\<time\>.rdp.
This tries to avoid the pop-up for replacement of existing rdp file during each rdp connection launch, hence providing better end-user experience. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 20
Default value: NO
Accept pipeline input: False
Accept wildcard characters: False
```

### -Rdplinkattribute
Citrix Gateway allows the configuration of rdpLinkAttribute parameter which can be used to fetch a list of RDP servers(IP/FQDN) that a user can access, from an Authentication server attribute(Example: LDAP, SAML).
Based on the list received, the RDP links will be generated and displayed to the user. 
Note: The Attribute mentioned in the rdpLinkAttribute should be fetched through corresponding authentication method.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 21
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Rdpvalidateclientip
This setting determines whether RDC launch is initiated by the valid client IP. 
Possible values = ENABLE, DISABLE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 22
Default value: DISABLE
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created rdpclientprofile item.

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
File Name : Invoke-ADCAddRdpclientprofile
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/rdp/rdpclientprofile/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

