# Invoke-ADCUpdateAuthenticationoauthidpprofile

## SYNOPSIS
Update Authentication configuration Object.

## SYNTAX

```
Invoke-ADCUpdateAuthenticationoauthidpprofile [-Name] <String> [[-Clientid] <String>]
 [[-Clientsecret] <String>] [[-Redirecturl] <String>] [[-Issuer] <String>] [[-Configservice] <String>]
 [[-Audience] <String>] [[-Skewtime] <Double>] [[-Defaultauthenticationgroup] <String>]
 [[-Relyingpartymetadataurl] <String>] [[-Refreshinterval] <Double>] [[-Encrypttoken] <String>]
 [[-Signatureservice] <String>] [[-Signaturealg] <String>] [[-Attributes] <String>] [[-Sendpassword] <String>]
 [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for OAuth Identity Provider (IdP) profile resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCUpdateAuthenticationoauthidpprofile -name <string>
```

An example how to update authenticationoauthidpprofile configuration Object(s).

## PARAMETERS

### -Name
Name for the new OAuth Identity Provider (IdP) single sign-on profile.
Must begin with an ASCII alphanumeric or underscore (_) character, and must contain only ASCII alphanumeric, underscore, hash (#), period (.), space, colon (:), at (@), equals (=), and hyphen (-) characters.
Cannot be changed after an action is created.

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

### -Clientid
Unique identity of the relying party requesting for authentication.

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

### -Clientsecret
Unique secret string to authorize relying party at authorization server.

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

### -Redirecturl
URL endpoint on relying party to which the OAuth token is to be sent.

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

### -Issuer
The name to be used in requests sent from Citrix ADC to IdP to uniquely identify Citrix ADC.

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

### -Configservice
Name of the entity that is used to obtain configuration for the current authentication request.
It is used only in Citrix Cloud.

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

### -Audience
Audience for which token is being sent by Citrix ADC IdP.
This is typically entity name or url that represents the recipient.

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

### -Skewtime
This option specifies the duration for which the token sent by Citrix ADC IdP is valid.
For example, if skewTime is 10, then token would be valid from (current time - 10) min to (current time + 10) min, ie 20min in all.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Defaultauthenticationgroup
This group will be part of AAA session's internal group list.
This will be helpful to admin in Nfactor flow to decide right AAA configuration for Relaying Party.
In authentication policy AAA.USER.IS_MEMBER_OF("\<default_auth_group\>") is way to use this feature.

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

### -Relyingpartymetadataurl
This is the endpoint at which Citrix ADC IdP can get details about Relying Party (RP) being configured.
Metadata response should include endpoints for jwks_uri for RP public key(s).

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

### -Refreshinterval
Interval at which Relying Party metadata is refreshed.

```yaml
Type: Double
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Encrypttoken
Option to encrypt token when Citrix ADC IDP sends one. 
Possible values = ON, OFF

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

### -Signatureservice
Name of the service in cloud used to sign the data.
This is applicable only if signature if offloaded to cloud.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Signaturealg
Algorithm to be used to sign OpenID tokens. 
Possible values = RS256, RS512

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

### -Attributes
Name-Value pairs of attributes to be inserted in idtoken.
Configuration format is name=value_expr@@@name2=value2_expr@@@. 
'@@@' is used as delimiter between Name-Value pairs.
name is a literal string whose value is 127 characters and does not contain '=' character. 
Value is advanced policy expression terminated by @@@ delimiter.
Last value need not contain the delimiter.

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

### -Sendpassword
Option to send encrypted password in idtoken. 
Possible values = ON, OFF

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

### -PassThru
Return details about the created authenticationoauthidpprofile item.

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
File Name : Invoke-ADCUpdateAuthenticationoauthidpprofile
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/authentication/authenticationoauthidpprofile/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

