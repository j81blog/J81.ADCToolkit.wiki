# Invoke-ADCAddContentinspectionaction

## SYNOPSIS
Add CI configuration Object.

## SYNTAX

```
Invoke-ADCAddContentinspectionaction [-Name] <String> [-Type] <String> [[-Servername] <String>]
 [[-Serverip] <String>] [[-Serverport] <Double>] [[-Icapprofilename] <String>] [[-Ifserverdown] <String>]
 [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for Content Inspection action resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddContentinspectionaction -name <string> -type <string>
```

An example how to add contentinspectionaction configuration Object(s).

## PARAMETERS

### -Name
Name of the remote service action.
Must begin with an ASCII alphabetic or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.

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

### -Type
Type of operation this action is going to perform.
following actions are available to configure: 
* ICAP - forward the incoming request or response to an ICAP server for modification. 
* INLINEINSPECTION - forward the incoming or outgoing packets to IPS server for Intrusion Prevention. 
* MIRROR - Forwards cloned packets for Intrusion Detection. 
* NOINSPECTION - This does not forward incoming and outgoing packets to the Inspection device. 
* NSTRACE - capture current and further incoming packets on this transaction. 
Possible values = ICAP, INLINEINSPECTION, MIRROR, NOINSPECTION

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

### -Servername
Name of the LB vserver or service.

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

### -Serverip
IP address of remoteService.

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

### -Serverport
Port of remoteService.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: 1344
Accept pipeline input: False
Accept wildcard characters: False
```

### -Icapprofilename
Name of the ICAP profile to be attached to the contentInspection action.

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

### -Ifserverdown
Name of the action to perform if the Vserver representing the remote service is not UP.
This is not supported for NOINSPECTION Type.
The Supported actions are: 
* RESET - Reset the client connection by closing it.
The client program, such as a browser, will handle this and may inform the user.
The client may then resend the request if desired. 
* DROP - Drop the request without sending a response to the user. 
* CONTINUE - It bypasses the ContentIsnpection and Continues/resumes the Traffic-Flow to Client/Server. 
Possible values = CONTINUE, DROP, RESET

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: RESET
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created contentinspectionaction item.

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
File Name : Invoke-ADCAddContentinspectionaction
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/contentinspection/contentinspectionaction/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

