## Reference Material
* [Google Material UI](https://material.io/)
* Twitter Bootstrap
* Adobe Spectrum

## Shared Experiences
* Accessible - All leading design systems provide accessible experiences to all users
  * This includes cross-platform experiences as well - e.g. mobile, desktop, tablet, mac, windows, etc

## Shared Styles
* Themeable (within reason)

## Shared Components
* todo

## Shared Misc
* todo

## Google Material UI
* Bold, graphic, intentional.  Subtle motion provides meaning and guides the user
* Provides the building blocks to build consistent, accessible experiences
* Colors are intentional and names are semantic - e.g. surface, background, error, primary, etc
* Separates **shape**, **elevation**, **status**, & other styles into separate entities.  Can be applied to elements freely
* Surfaces are the core container element for building UI components (higher level, may not be low-level component?)
* See [default elevation values image](https://material.io/design/environment/elevation.html#default-elevations) for reference
* Surfaces are different than Containers.  Containers are used to contain general content, including surfaces.
  * Note - Surfaces appear to be the "accessible" or "interactive" component while "containers" are styleless elements used to group or contain others
* Some components dynamically change from one "type" to another (e.g. [sidenav to tabs on different screen sizes](https://material.io/design/layout/component-behavior.html#responsive-patterns))
  * Take a deeper look at the other behaviors to explore possible solutions
* GENIUS SOLUTION ABOUT LAYERED UI STATES (I had the thought, then I saw Material did it!) - They use semi-transparent background colors in `::before` pseudoelements to apply state effects.  Stacking the same semi-transparent background color results in progressively stronger values of that color, so when you hover an element inside another element that has a hover effect, both of them stack for the nested element!

## Twitter Bootstrap
* todo

## Adobe Spectrum
* todo

## Ideas to Explore
* Build a "mask" component for applying shapes to content (see [Transforming Material](https://material.io/design/environment/surfaces.html#properties) section for visual)
* Build a layered UI using named slots and z-index to position top-level slots for specific application layers
  * Possible layers include: **content**, **navigation**, **drawer**, **modal**, **alert**
  * Note - this does not restrict a lower layer component from _**appearing**_ as if it is at the same elevation as a higher layer component (via styles such as `box-shadow`), it means higher layer components will _**render**_ above lower layer components, potentially blocking the content on lower layers
* Single-theme style system - apply different themes by overriding one or more CSS variables
* Build a layout component for handling layout across device sizes & orientations (likely w/ CSS Grid styles)