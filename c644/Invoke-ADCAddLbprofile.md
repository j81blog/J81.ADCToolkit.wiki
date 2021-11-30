# Invoke-ADCAddLbprofile

## SYNOPSIS
Add Load Balancing configuration Object.

## SYNTAX

```
Invoke-ADCAddLbprofile [-Lbprofilename] <String> [[-Dbslb] <String>] [[-Processlocal] <String>]
 [[-Httponlycookieflag] <String>] [[-Cookiepassphrase] <String>] [[-Usesecuredpersistencecookie] <String>]
 [[-Useencryptedpersistencecookie] <String>] [[-Literaladccookieattribute] <String>]
 [[-Computedadccookieattribute] <String>] [[-Storemqttclientidandusername] <String>]
 [[-Lbhashalgorithm] <String>] [[-Lbhashfingers] <Double>] [-PassThru] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for LB profile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddLbprofile -lbprofilename <string>
```

An example how to add lbprofile configuration Object(s).

## PARAMETERS

### -Lbprofilename
Name of the LB profile.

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

### -Dbslb
Enable database specific load balancing for MySQL and MSSQL service types. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Processlocal
By turning on this option packets destined to a vserver in a cluster will not under go any steering.
Turn this option for single pa 
cket request response mode or when the upstream device is performing a proper RSS for connection based distribution. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Httponlycookieflag
Include the HttpOnly attribute in persistence cookies.
The HttpOnly attribute limits the scope of a cookie to HTTP requests and helps mitigate the risk of cross-site scripting attacks. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: ENABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cookiepassphrase
Use this parameter to specify the passphrase used to generate secured persistence cookie value.
It specifies the passphrase with a maximum of 31 characters.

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

### -Usesecuredpersistencecookie
Encode persistence cookie values using SHA2 hash. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Useencryptedpersistencecookie
Encode persistence cookie values using SHA2 hash. 
Possible values = ENABLED, DISABLED

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: DISABLED
Accept pipeline input: False
Accept wildcard characters: False
```

### -Literaladccookieattribute
String configured as LiteralADCCookieAttribute will be appended as attribute for Citrix ADC cookie (for example: LB cookie persistence, GSLB site persistence, CS cookie persistence, LB group cookie persistence). 
Sample usage - 
add lb profile lbprof -LiteralADCCookieAttribute ";SameSite=None".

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

### -Computedadccookieattribute
ComputedADCCookieAttribute accepts ns variable as input in form of string starting with $ (to understand how to configure ns variable, please check man add ns variable).
policies can be configured to modify this variable for every transaction and the final value of the variable after policy evaluation will be appended as attribute to Citrix ADC cookie (for example: LB cookie persistence, GSLB sitepersistence, CS cookie persistence, LB group cookie persistence).
Only one of ComputedADCCookieAttribute, LiteralADCCookieAttribute can be set. 
Sample usage - 
add ns variable lbvar -type TEXT(100) -scope Transaction 
add ns assignment lbassign -variable $lbvar -set "\\\\";SameSite=Strict\\\\"" 
add rewrite policy lbpol \<valid policy expression\> lbassign 
bind rewrite global lbpol 100 next -type RES_OVERRIDE 
add lb profile lbprof -ComputedADCCookieAttribute "$lbvar" 
For incoming client request, if above policy evaluates TRUE, then SameSite=Strict will be appended to ADC generated cookie.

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

### -Storemqttclientidandusername
This option allows to store the MQTT clientid and username in transactional logs. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: NO
Accept pipeline input: False
Accept wildcard characters: False
```

### -Lbhashalgorithm
This option dictates the hashing algorithm used for hash based LB methods (URLHASH, DOMAINHASH, SOURCEIPHASH, DESTINATIONIPHASH, SRCIPDESTIPHASH, SRCIPSRCPORTHASH, TOKEN, USER_TOKEN, CALLIDHASH). 
Possible values = DEFAULT, PRAC, JARH

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: DEFAULT
Accept pipeline input: False
Accept wildcard characters: False
```

### -Lbhashfingers
This option is used to specify the number of fingers to be used in PRAC and JARH algorithms for hash based LB methods.
Increasing the number of fingers might give better distribution of traffic at the expense of additional memory.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: 256
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created lbprofile item.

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
File Name : Invoke-ADCAddLbprofile
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/lb/lbprofile/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

