---
external help file: J81.ADCToolkit-help.xml
Module Name: J81.ADCToolkit
online version:
schema: 2.0.0
---

# Invoke-ADCNitroApi

## SYNOPSIS
Invoke ADC NITRO REST API

## SYNTAX

```
Invoke-ADCNitroApi [-ADCSession] <PSObject> [-Method] <String> [-Type] <String> [[-Resource] <String>]
 [[-Action] <String>] [[-Arguments] <Hashtable>] [[-Query] <Hashtable>] [[-Filters] <Hashtable>]
 [[-Payload] <Hashtable>] [-GetWarning] [-Summary] [[-OnErrorAction] <String>] [[-NitroPath] <String>]
 [<CommonParameters>]
```

## DESCRIPTION
Invoke ADC NITRO REST API

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCNitroApi -ADCSession $ADCSession -Method GET -Type nsip
```

### EXAMPLE 2
```
$Payload = @{ name = $name }
```

Invoke-ADCNitroApi -ADCSession $ADCSession -Method POST -NitroPath nitro/v1/config -Type lbvserver -Action enable -Payload $Payload

## PARAMETERS

### -ADCSession
An existing custom ADC Web Request Session object returned by Connect-ADCNode

```yaml
Type: PSObject
Parameter Sets: (All)
Aliases: Session

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Method
Specifies the method used for the web request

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
Type of the ADC appliance resource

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

### -Resource
Name of the ADC appliance resource, optional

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

### -Action
Name of the action to perform on the ADC appliance resource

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

### -Arguments
One or more arguments for the web request, in hashtable format

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: @{ }
Accept pipeline input: False
Accept wildcard characters: False
```

### -Query
Specifies a query that can be send  in the web request

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: @{ }
Accept pipeline input: False
Accept wildcard characters: False
```

### -Filters
Specifies a filter that can be send to the remote server, in hashtable format

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: @{ }
Accept pipeline input: False
Accept wildcard characters: False
```

### -Payload
Payload  of the web request, in hashtable format

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: @{ }
Accept pipeline input: False
Accept wildcard characters: False
```

### -GetWarning
Switch parameter, when turned on, warning message will be sent in 'message' field and 'WARNING' value is set in severity field of the response in case there is a warning.
Turned off by default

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

### -Summary
Return a subset of the requested data (if supported)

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

### -OnErrorAction
Use this parameter to set the onerror status for nitro request.
Applicable only for bulk requests.
Acceptable values: "EXIT", "CONTINUE", "ROLLBACK", default to "EXIT"

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: EXIT
Accept pipeline input: False
Accept wildcard characters: False
```

### -NitroPath
Specify the nitro path to the specified command.
E.g.
'nitro/v1/config'

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: Nitro/v1/config
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
File Name : Invoke-ADCNitroApi
Version   : v2111.1520
Author    : John Billekens
Requires  : PowerShell v5.1 and up
            ADC 11.x and up
            Initial source https://github.com/devblackops/NetScaler

## RELATED LINKS
