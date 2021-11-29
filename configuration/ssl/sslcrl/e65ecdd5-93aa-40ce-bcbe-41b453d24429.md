# Invoke-ADCAddSslcrl

## SYNOPSIS
Add SSL configuration Object.

## SYNTAX

```
Invoke-ADCAddSslcrl [-Crlname] <String> [-Crlpath] <String> [[-Inform] <String>] [[-Refresh] <String>]
 [[-Cacert] <String>] [[-Method] <String>] [[-Server] <String>] [[-Url] <String>] [[-Port] <Int32>]
 [[-Basedn] <String>] [[-Scope] <String>] [[-Interval] <String>] [[-Day] <Double>] [[-Time] <String>]
 [[-Binddn] <String>] [[-Password] <String>] [[-Binary] <String>] [-PassThru] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Configuration for Certificate Revocation List resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCAddSslcrl -crlname <string> -crlpath <string>
```

An example how to add sslcrl configuration Object(s).

## PARAMETERS

### -Crlname
Name for the Certificate Revocation List (CRL).
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Cannot be changed after the CRL is created.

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

### -Crlpath
Path to the CRL file.
/var/netscaler/ssl/ is the default path.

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

### -Inform
Input format of the CRL file.
The two formats supported on the appliance are: 
PEM - Privacy Enhanced Mail. 
DER - Distinguished Encoding Rule. 
Possible values = DER, PEM

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: PEM
Accept pipeline input: False
Accept wildcard characters: False
```

### -Refresh
Set CRL auto refresh. 
Possible values = ENABLED, DISABLED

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

### -Cacert
CA certificate that has issued the CRL.
Required if CRL Auto Refresh is selected.
Install the CA certificate on the appliance before adding the CRL.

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

### -Method
Method for CRL refresh.
If LDAP is selected, specify the method, CA certificate, base DN, port, and LDAP server name.
If HTTP is selected, specify the CA certificate, method, URL, and port.
Cannot be changed after a CRL is added. 
Possible values = HTTP, LDAP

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

### -Server
IP address of the LDAP server from which to fetch the CRLs.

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

### -Url
URL of the CRL distribution point.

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

### -Port
Port for the LDAP server.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Basedn
Base distinguished name (DN), which is used in an LDAP search to search for a CRL.
Citrix recommends searching for the Base DN instead of the Issuer Name from the CA certificate, because the Issuer Name field might not exactly match the LDAP directory structure's DN.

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

### -Scope
Extent of the search operation on the LDAP server.
Available settings function as follows: 
One - One level below Base DN. 
Base - Exactly the same level as Base DN. 
Possible values = Base, One

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: One
Accept pipeline input: False
Accept wildcard characters: False
```

### -Interval
CRL refresh interval.
Use the NONE setting to unset this parameter. 
Possible values = MONTHLY, WEEKLY, DAILY, NOW, NONE

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Day
Day on which to refresh the CRL, or, if the Interval parameter is not set, the number of days after which to refresh the CRL.
If Interval is set to MONTHLY, specify the date.
If Interval is set to WEEKLY, specify the day of the week (for example, Sun=0 and Sat=6).
This parameter is not applicable if the Interval is set to DAILY.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Time
Time, in hours (1-24) and minutes (1-60), at which to refresh the CRL.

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

### -Binddn
Bind distinguished name (DN) to be used to access the CRL object in the LDAP repository if access to the LDAP repository is restricted or anonymous access is not allowed.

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

### -Password
Password to access the CRL in the LDAP repository if access to the LDAP repository is restricted or anonymous access is not allowed.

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

### -Binary
Set the LDAP-based CRL retrieval mode to binary. 
Possible values = YES, NO

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 18
Default value: NO
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return details about the created sslcrl item.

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
File Name : Invoke-ADCAddSslcrl
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/ssl/sslcrl/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

