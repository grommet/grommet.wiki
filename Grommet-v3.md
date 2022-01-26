This page is a place to gather things that should be removed or considered for v3 of Grommet. It is important to note that **v3 is not currently in development or planned**. This is just a place to collect things should we consider a v3 in the future.

## Issues
* Property consolidation ([#2529](https://github.com/grommet/grommet/issues/2529))
* Evaluate Linaria vs Styled Components ([#5818](https://github.com/grommet/grommet/pull/5818))
* Evaluate supporting Emotion ([#2641](https://github.com/grommet/grommet/issues/2641))
* Standardize font styling ([#2829](https://github.com/grommet/grommet/issues/2829))
* Border radius inconsistency ([#3117](https://github.com/grommet/grommet/issues/3117))


## Deprecated
### Components
* RoutedButton
* RoutedAnchor

### Theme props
* accordion.hover.color
* formfield.border.error.color (error.border.color should be used instead)
* drop.shadowSize (use elevation instead)
* global.input.weight (use global.input.font.weight instead)

### Props
* Chart - `color` opacity. (Opacity is deprecated, use top level opacity)
* Select - `value` Element. (Passing an element is deprecated. Instead, use the 'valueLabel' property.)
* Select - `selected` (This is deprecated in favor of indicating the selected values via the 'value' property.)
* Layer - `animate` (Instead, use 'animation’)
* TextInput - `onSelect` (use onSuggestionSelect instead)
* Chart - `size=“full”` ('full' is deprecated as 'fill' is more consistent with how that term is used elsewhere.)
* Text - `tag` (This is deprecated in favor of indicating the DOM tag via the 'as' property.)
* Grid - `tag` (This is deprecated in favor of indicating the DOM tag via the 'as' property.)
* Box - `tag` (This is deprecated in favor of indicating the DOM tag via the 'as' property.)
* Button - `plain` (When using the kind button (i.e. button.default on the theme), the usage of plain is deprecated.)
	NOTE - should button kind be default and we remove regular button?
