# New-UDLanguageSelector

## SYNOPSIS
Creates a persistent Universal Dashboard language selector.

## SYNTAX

```
New-UDLanguageSelector [-Language] <String> [-Name] <String> [[-ModuleBase] <String>]
 [[-LanguageDisplayName] <IDictionary>] [[-Id] <String>] [[-ClassName] <String>] [[-CookieName] <String>]
 [[-CookieMaxAge] <Int32>] [-UseLanguageLabel] [-UseNativeLanguageName] [[-Sx] <IDictionary>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Discovers localization cultures from the consuming module and renders a
Universal Dashboard select element.
An explicit selection is persisted
in a browser cookie and the page is reloaded so server-side localization
can resolve the new language.

ModuleBase is optional.
When omitted, the consuming module is resolved
through invocation metadata and the first non-helper module in the
PowerShell call stack.

## EXAMPLES

### EXAMPLE 1
```
New-UDLanguageSelector -Language 'en' -Name 'PSUConfigDemo'
```

Discovers resources from the calling module and renders full names.

### EXAMPLE 2
```
$selectorParameters = @{
    Language        = 'fr'
    Name            = 'PSUConfigDemo'
    UseLanguageLabel = $true
    ClassName       = 'site-language-selector'
    Sx              = @{
        alignSelf = 'center'
        height    = '36px'
        '& .MuiSelect-select' = @{
            paddingTop    = '2px'
            paddingBottom = '2px'
        }
    }
}
New-UDLanguageSelector @selectorParameters
```

Renders a compact selector using automatically discovered languages.

### EXAMPLE 3
```
New-UDLanguageSelector -Language 'fr' -Name 'PSUConfigDemo' -UseNativeLanguageName
```

Renders each option using the language's own name.

## PARAMETERS

### -ClassName
A CSS class applied to the visual select root for site-level styling.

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

### -CookieMaxAge
The cookie lifetime in seconds.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: 31536000
Accept pipeline input: False
Accept wildcard characters: False
```

### -CookieName
The browser cookie used to persist an explicit selection.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: PSULanguage
Accept pipeline input: False
Accept wildcard characters: False
```

### -Id
The dashboard element identifier assigned to the selector.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: Ud-language-selector
Accept pipeline input: False
Accept wildcard characters: False
```

### -Language
The currently selected language identifier.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -LanguageDisplayName
Optional language identifiers and custom display names.
Languages without
an override use their English CultureInfo name unless
UseNativeLanguageName is specified.

```yaml
Type: IDictionary
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ModuleBase
The module base containing culture directories.
When omitted, the
consuming caller module is resolved automatically.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: $(if ($callingModule = ((Get-PSCallStack)[0]).InvocationInfo.MyCommand.Module) { $callingModule.ModuleBase })
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
The localization resource bundle name used to discover culture folders.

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

### -Sx
Material UI style overrides passed directly to New-UDSelect.

```yaml
Type: IDictionary
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: @{}
Accept pipeline input: False
Accept wildcard characters: False
```

### -UseLanguageLabel
Displays compact uppercase culture identifiers, such as EN and FR,
instead of full language names.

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

### -UseNativeLanguageName
Displays each culture's native name, such as English, français, and
Deutsch, instead of its English name.
Cannot be combined with
UseLanguageLabel.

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



