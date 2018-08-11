## Experimental! Experimental! Experimental! Experimental!

Welcome! 
And let me tell you right away, that I'm excited to greet you here. I love this feature and welcome any feedback about it.

## Including a chart from bloodmallet.com in a page

This feature is development right now, so things might change quite heavily. If you have feature requests, let me know.

## Requirements

- Highcharts license on your end (if your website is a commercial one)
- include Highcharts script before this script (see Minimal example)
- add the class `bloodmallet_chart` to a `<div>` of your choice (see Scheme for more information)


A link back to bloodmallet.com is not required but **highly appreciated**. You can also check out how to support this project:
- [Patreon](https://www.patreon.com/bloodmallet) 
- [PayPal](https://www.paypal.me/bloodmallet)

## Minimal example
Creates a patchwerk trinkets chart with data for elemental shamans.
```html
<div 
  id="unique-id" 
  class="bloodmallet_chart" 
  data-wow-class="shaman" 
  data-wow-spec="elemental"
>Loading...</div>

<script src="https://code.highcharts.com/highcharts.js"></script>
<script src="https://bloodmallet.com/js/bloodmallet_chart_import.min.js"></script>
```

## Maximum example
Creates an identical chart to the minimal example above.
```html
<div 
  id="unique-id-2" 
  class="bloodmallet_chart" 
  data-wow-class="shaman" 
  data-wow-spec="elemental" 
  data-fight-style="patchwerk"
  data-type="trinkets"
  data-background-color="#343a40" 
  data-font-color="#f8f9fa" 
  data-tooltip-engine="wowdb"
>Loading...</div>

<script src="https://code.highcharts.com/highcharts.js"></script>
<script src="https://bloodmallet.com/js/bloodmallet_chart_import.min.js"></script>
```

## Scheme

### Required in each div
- id="[some-unique-id]"
- class="bloodmallet_chart" 
- data-wow-class="[wow_class]"
- data-wow-spec="[wow_spec]"

### Optional
- data-type="[data_type]"
- data-fight-style="[fight_style]"
- data-tooltip-engine="[tooltip_engine]"
- data-background-color="[color]"
- data-font-color="[color]"

## [placeholder] explanations

### [data_type] options
What type of data should the chart show?
- trinkets - default
- azerite_items_chest
- azerite_items_head
- azerite_items_shoulders
- azerite_traits_itemlevel
- azerite_traits_stacking

### [fight_style] options
What Fightstyle should be used for the chart?
- patchwerk - default
- hecticaddcleave

### [wow_class] examples
About which World of Warcraft class the chart be?
- death_knight
- demon_hunter
- ...

### [wow_spec] examples
About which World of Warcraft spec of the given class should the chart be?
- blood
- frost
- unholy
- havoc
- vengeance
- ...

### [tooltip_engine] options
What kind of links should be generated to allow tooltips?
- wowhead - default
- wowdb
- none

### [color] examples
You want to apply your own colors? Go ahead:
- red
- #343a40

## Getting data from bloodmallet.com
All data is public. You can always get it for free from `bloodmallet.com/json/[data_type]/[file_name].json` or fork this repository.