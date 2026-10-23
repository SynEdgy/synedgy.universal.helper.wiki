# Resolve-PSULocalizationLanguage

## SYNOPSIS
Resolves a supported language for a localization resource.

## SYNTAX

```
Resolve-PSULocalizationLanguage [-Name] <String> [[-ModuleBase] <String>] [[-PreferredLanguage] <String>]
 [[-AcceptLanguage] <String>] [[-DefaultUILanguage] <String>] 
 [<CommonParameters>]
```

## DESCRIPTION
Selects a resource-backed language by checking an explicit preference
first and then evaluating an HTTP Accept-Language value by quality and
order.
Exact and parent culture resources are considered before the
configured default language.

## EXAMPLES

### EXAMPLE 1
```
Resolve-PSULocalizationLanguage -Name 'PSUConfigDemo' -PreferredLanguage 'fr' -AcceptLanguage 'en-US,en;q=0.9'
```

Returns fr because the explicit preference takes precedence.

## PARAMETERS

### -AcceptLanguage
An HTTP Accept-Language header value.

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

### -DefaultUILanguage
The language returned when no explicit or request preference resolves
to an available localization resource.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: En
Accept pipeline input: False
Accept wildcard characters: False
```

### -ModuleBase
The module base containing culture directories.
When omitted, the
command resolves the consuming caller module automatically.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: $(if ($callingModule = ((Get-PSCallStack)[0]).InvocationInfo.MyCommand.Module) { $callingModule.ModuleBase })
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
The mandatory base name of the localization resource bundle.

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

### -PreferredLanguage
An explicit language preference, such as a persisted user selection.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.String
## NOTES

## RELATED LINKS



