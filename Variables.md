## Variables

#### Guidelines
##### Variable Format
* All static SCSS variables at Longbeard should regularly follow the [kebab format](http://wiki.c2.com/?KebabCase)
##### Variables should:
* Indicate clearly their purpose by their name
    * _i.e. `$animation-duration` would be a good name for a css animation duration variable_
* Only be static references
    * Variables should be treated as immutable and should only contain properties that will not change.
    * Dynamic references can be made using the SCSS extension `%` and `@extend` methods.
* Avoid containing fixed spacing properties such as `padding` or `margin`.
* Follow the format outlined in the [`_variables.scss`](https://github.com/LongbeardCreative/sass-master/blob/master/scss/utilities/_variables.scss) partial.

#### Adding New Variables
##### Project Specific Variables
* Default variables are set in `sass-master` for all projects at the top of the [`_variables.scss`](https://github.com/LongbeardCreative/sass-master/blob/master/scss/utilities/_variables.scss) partial
* Additional project-specific variables should be added to the end of the document with a comment for the explanation of the variable. New variables should be made mention of in the project's slack channel and/or to the project leader
    * _Poorly documented variables can be the source of major confusion in a project; avoid this with good communication and explanation_
##### Global Variables
* If you find that you and your team are often using the same [project specific](#project-specific) variables it may be wise to include that variables across all Longbeard projects.
    * Please create an issue in the [sass-master repo](https://github.com/LongbeardCreative/sass-master) outlining the new variable you wish to add globally as well as a short explanation of it's purpose and usage.
    * There may be some internal discussion from project leaders and developers in order to fine tune and deploy this new variable

#### Current Global Variables
**`$color[n]`** Describes a color in order of primacy specific to the current project. Colors should be stored in HEX format and numbered without a connecting hyphen.  
  
**`$col`** Describes a single column of the inner grid by percentage of the inner grid container. _Defaults to 8.3% or 1/12_  
  
**`$col-vw`** Describes a single column of the full viewport by percentage of the browser width. _Defaults to 8.3vw or 1/12_  
  
**`$transition`** Describes the default transition properties for the website.  
_Can be made into an extension or minor mixin if there are many transitions used across the site._