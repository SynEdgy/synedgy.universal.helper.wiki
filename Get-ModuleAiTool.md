# Get-ModuleAiTool

## SYNOPSIS
Retrieves the AI tool metadata for functions decorated with [AiTool()] in a module.

## SYNTAX

```
Get-ModuleAiTool [[-Module] <ModuleSpecification>] [[-Environment] <String>] [-Authenticated] [-Mcp]
 [<CommonParameters>]
```

## DESCRIPTION
Scans the exported functions of a module for the AiTool attribute and builds a
metadata dictionary for each one, suitable for registering with PowerShell
Universal via New-PSUScript and New-PSUAiTool (see Import-PSUAiTool).

## EXAMPLES

### EXAMPLE 1
```
Get-ModuleAiTool -Module PSUConfig
```

## PARAMETERS

### -Authenticated
Overrides whether discovered tools require an authenticated user.
Falls back to
the Authenticated value set on the attribute.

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
Overrides the PSU environment the backing script should run in.
Falls back to the
Environment set on the attribute, when present.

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
Overrides whether discovered tools are exposed through MCP.
Falls back to the Mcp
value set on the attribute (defaults to $true).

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Collections.IDictionary
## NOTES

## RELATED LINKS



