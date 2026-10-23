# New-UDPsuJobHeader

## SYNOPSIS
Renders a summary header card for a PowerShell Universal job.

## SYNTAX

```
New-UDPsuJobHeader [-Job] <Object> [[-ElementId] <String>] [[-Theme] <String>] [[-CustomCss] <String>]
 [[-Language] <String>] [[-DefaultUILanguage] <String>] 
 [<CommonParameters>]
```

## DESCRIPTION
Produces a styled HTML metadata card showing the script path, a
copy-to-clipboard job ID chip, status badge, and timestamps
(Created, Started, Completed, Duration).
Designed to pair with
New-UDPsuJobTerminalView on a job detail page, but can be used
independently wherever a concise job summary is needed.

Colors are driven by CSS custom properties defined in a per-instance
<style> block (see Get-UDPsuJobThemeStyleBlock in synedgy.universal.helper),
so the card automatically follows PSU's own light/dark theme switch (Theme
'Auto', the default), or can be forced to a specific theme, or further
customized via -CustomCss.

## EXAMPLES

### EXAMPLE 1
```
$job = Get-PSUJob -Id $id -AppToken $token
New-UDPsuJobHeader -Job $job
```

### EXAMPLE 2
```
# Typical usage on a job detail page
$job = Get-PSUJob -Id ([Int64]$id)
New-UDPsuJobHeader -Job $job
New-UDPsuJobTerminalView -JobId $job.Id -JobStatus ([string]$job.Status) `
    -JobOutputSnapshot @($job.Output) -IncludeStructuredTable
```

### EXAMPLE 3
```
# Force dark theme regardless of PSU's ambient theme
New-UDPsuJobHeader -Job $job -Theme Dark
```

## PARAMETERS

### -CustomCss
Optional raw CSS appended after the theme rules, so it naturally overrides
them.
For example, override a single color variable:
'#psu-job-header-123 { --psu-term-accent: #ff00ff; }'.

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
Module-configured default language used before the mandatory English
fallback.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: En
Accept pipeline input: False
Accept wildcard characters: False
```

### -ElementId
Root element id, used to scope the theme CSS to this instance.
Defaults
to "psu-job-header-<JobId>".

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: ('psu-job-header-{0}' -f $Job.Id)
Accept pipeline input: False
Accept wildcard characters: False
```

### -Job
The PSU job object returned by Get-PSUJob.
Used to derive all
displayed fields.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Language
Requested language for the component-owned job-header resource.
Defaults
to English for backward compatibility.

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

### -Theme
'Auto' (default) follows PSU's own theme switch live, with no page reload
required.
'Light' or 'Dark' force that theme for this component instance
regardless of the ambient PSU theme.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: Auto
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Void
## NOTES

## RELATED LINKS



