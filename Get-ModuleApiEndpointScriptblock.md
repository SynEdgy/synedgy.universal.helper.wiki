# Get-ModuleApiEndpointScriptblock

## SYNOPSIS
Returns a scriptblock that can be used as an endpoint for a PSU API.

## SYNTAX

```
Get-ModuleApiEndpointScriptblock [-ModuleApiEndpoint] <IDictionary> 
 [<CommonParameters>]
```

## DESCRIPTION
This function returns a scriptblock that can be used as an endpoint for the module API.
The scriptblock will return the module's API endpoints.

## EXAMPLES

### EXAMPLE 1
```
$scriptBlock = Get-ModuleApiEndpointScriptblock
Invoke-Command -ScriptBlock $scriptBlock
```

## PARAMETERS

### -ModuleApiEndpoint
{{ Fill ModuleApiEndpoint Description }}

```yaml
Type: IDictionary
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### [PSCustomObject[]] - An array of custom objects representing the module's API endpoints.
## NOTES

## RELATED LINKS



