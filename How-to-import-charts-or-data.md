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
  id="unique-id-1" 
  class="bloodmallet_chart" 
  data-wow-class="shaman" 
  data-wow-spec="elemental"
>Loading...</div>

<script src="https://code.highcharts.com/highcharts.js"></script>
<script src="https://bloodmallet.com/js/bloodmallet_chart_import.min.js"></script>
```

![Minimal Example image](https://user-images.githubusercontent.com/9075987/44001839-8c898cfa-9e39-11e8-8bff-1e42c7a5f047.png)

## Maximal example
Creates an identical chart to the minimal example above.
```html
<div 
  id="unique-id-2" 
  class="bloodmallet_chart" 
  data-wow-class="shaman" 
  data-wow-spec="elemental" 
  data-chart-engine="highcharts"
  data-tooltip-engine="wowhead"
  data-type="trinkets"
  data-fight-style="patchwerk"
  data-entries="7"
  data-background-color="#343a40" 
  data-font-color="#f8f9fa" 
  data-axis-color="#828282"
>Loading...</div>

<script src="https://code.highcharts.com/highcharts.js"></script>
<script src="https://bloodmallet.com/js/bloodmallet_chart_import.min.js"></script>
```


## Scheme

### Required in each div
- id="[some-unique-id]"
> Whatever you like, but it must be unique within the page.
- class="bloodmallet_chart" 
> The script looks for this class.
- data-wow-class="[wow_class]"
> World of Warcraft Class
- data-wow-spec="[wow_spec]"
> World of Warcraft Spec

### Optional
- data-chart-engine="[chart_engine]"
> The chart lib you're using.
- data-tooltip-engine="[tooltip_engine]"
> Tooltip generator you're using.
- data-type="[data_type]"
> Data type (trinkets, azerite_traits...)
- data-fight-style="[fight_style]"
> SimulationCraft fight style
- data-entries="[number]"
> How many entries should be shown.
- data-background-color="[color]"
> Background color of the chart and its elements.
- data-font-color="[color]"
> Primary font color
- data-axis-color="[color]"
> Axis color

## [placeholder] explanations

### [chart_engine] options
What chart rendering libs are supported?
- highcharts - default (currently live highcharts version)
- highcharts_old (highcharts 4.1, read the warning below)

`highcharts_old` has some minor style problems. Try it out and ideally provide a pull request to improve the importer.

### [tooltip_engine] options
What kind of links should be generated to allow tooltips?
- wowhead - default
- wowdb
- none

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

### [color] examples
You want to apply your own colors? Go ahead:
- red
- #343a40


## Getting data from bloodmallet.com
All data is public. You can always get it for free from `bloodmallet.com/json/[data_type]/[file_name].json` or fork this repository.