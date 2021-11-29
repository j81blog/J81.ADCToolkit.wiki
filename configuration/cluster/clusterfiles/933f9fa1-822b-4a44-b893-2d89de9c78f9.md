# Invoke-ADCSyncClusterfiles

## SYNOPSIS
Sync cluster configuration Object.

## SYNTAX

```
Invoke-ADCSyncClusterfiles [[-Mode] <String[]>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Configuration for files resource.

## EXAMPLES

### EXAMPLE 1
```
Invoke-ADCSyncClusterfiles
```

An example how to sync clusterfiles configuration Object(s).

## PARAMETERS

### -Mode
The directories and files to be synchronized.
The available settings function as follows: 
Mode Paths 
all /nsconfig/ssl/ 
/var/netscaler/ssl/ 
/var/vpn/bookmark/ 
/nsconfig/dns/ 
/nsconfig/htmlinjection/ 
/netscaler/htmlinjection/ens/ 
/nsconfig/monitors/ 
/nsconfig/nstemplates/ 
/nsconfig/ssh/ 
/nsconfig/rc.netscaler 
/nsconfig/resolv.conf 
/nsconfig/inetd.conf 
/nsconfig/syslog.conf 
/nsconfig/ntp.conf 
/nsconfig/httpd.conf 
/nsconfig/sshd_config 
/nsconfig/hosts 
/nsconfig/enckey 
/var/nslw.bin/etc/krb5.conf 
/var/nslw.bin/etc/krb5.keytab 
/var/lib/likewise/db/ 
/var/download/ 
/var/wi/tomcat/webapps/ 
/var/wi/tomcat/conf/Catalina/localhost/ 
/var/wi/java_home/lib/security/cacerts 
/var/wi/java_home/jre/lib/security/cacerts 
/var/netscaler/locdb/ 
ssl /nsconfig/ssl/ 
/var/netscaler/ssl/ 
bookmarks /var/vpn/bookmark/ 
dns /nsconfig/dns/ 
htmlinjection /nsconfig/htmlinjection/ 
imports /var/download/ 
misc /nsconfig/license/ 
/nsconfig/rc.conf 
all_plus_misc Includes *all* files and /nsconfig/license/ and /nsconfig/rc.conf. 
Possible values = all, bookmarks, ssl, htmlinjection, imports, misc, dns, krb, AAA, app_catalog, all_plus_misc, all_minus_misc

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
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
File Name : Invoke-ADCSyncClusterfiles
Version   : v2111.2521
Author    : John Billekens
Reference : https://developer-docs.citrix.com/projects/citrix-adc-nitro-api-reference/en/latest/configuration/cluster/clusterfiles/
Requires  : PowerShell v5.1 and up
            ADC 13.x and up.
            ADC 12 and lower may work, not guaranteed.

## RELATED LINKS

[https://blog.j81.nl](https://blog.j81.nl)

