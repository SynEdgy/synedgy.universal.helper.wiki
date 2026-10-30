# Get-ModuleApiEndpoint

## SYNOPSIS
Retrieves the API endpoint for the current module.

## SYNTAX

```
Get-ModuleApiEndpoint [[-Module] <ModuleSpecification>] [[-LogLevel] <String[]>] [[-Environment] <String>]
 [-Authentication] [[-ApiPrefix] <String>] [[-Documentation] <String>] [[-Role] <String[]>]
 [<CommonParameters>]
```

## DESCRIPTION
Imports the specified module into the current runspace, then retrieves API endpoint
metadata from its exported public functions.

## EXAMPLES

### EXAMPLE 1
```
Get-ModuleApiEndpoint
```

## PARAMETERS

### -ApiPrefix
{{ Fill ApiPrefix Description }}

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

### -Authentication
{{ Fill Authentication Description }}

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

### -Documentation
{{ Fill Documentation Description }}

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

### -Environment
{{ Fill Environment Description }}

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

### -LogLevel
{{ Fill LogLevel Description }}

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

### -Module
{{ Fill Module Description }}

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

### -Role
{{ Fill Role Description }}

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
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



