# Import-PSUAiTool

## SYNOPSIS
Discovers functions decorated with [AiTool()] in a module and registers them as
PowerShell Universal AI tools.

## SYNTAX

```
Import-PSUAiTool [[-Module] <ModuleSpecification>] [[-Environment] <String>] [-Authenticated] [-Mcp]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
For each function found via Get-ModuleAiTool, ensures a backing PSU Script
resource exists (New-PSUScript, keyed by <Module>\<Command>) and registers the
corresponding AI tool (New-PSUAiTool).
Unlike Import-PSUEndpoint, which builds an
inline wrapper scriptblock for New-PSUEndpoint, New-PSUAiTool requires an existing
Script resource referenced by its ScriptFullPath.
The backing script is only
created when one doesn't already exist for that identity -- if it was already
explicitly declared elsewhere (e.g.
scripts.ps1) with more specific settings
(Role, Timeout, Tags, etc.), that declaration is left untouched rather than
being overwritten by this bare-bones one on every config reload.
New-PSUAiTool
itself is idempotent when called repeatedly with the same identity, which is
safe since PSU resource declaration files are re-executed on every config
reload.

## EXAMPLES

### EXAMPLE 1
```
Import-PSUAiTool -Module PSUConfig -Environment 'PSUConfig'
```

## PARAMETERS

### -Authenticated
Forces whether discovered tools require an authenticated user, overriding the
AiTool attribute's value.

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

### -Environment
The PSU environment the backing script should run in.
Falls back to the
Environment set on the AiTool attribute, when present.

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

### -Mcp
Forces whether discovered tools are exposed through MCP, overriding the AiTool
attribute's value.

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

### -Module
The module to scan for AI tool functions.

```yaml
Type: ModuleSpecification
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS



