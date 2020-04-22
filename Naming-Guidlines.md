### CSS Variables

Each component should define CSS variables for each of the styles used in that component. These variables should be named for the section of the component which they effect, and the particular style to which they are applied. Each name should be expressed in kabob case.

**Example:** Given a section a component referred to as 'Title Row', the variable used to style the `background` css attribute should be: `title-row-background`

### Style Input Attributes

In general each component should expose, as [HostBindings](https://angular.io/api/core/HostBinding), [Inputs](https://angular.io/api/core/Input) for each of the local css variables used in styling the component. The attribute name should be camel case

**Example:** Given the css variable `--bottom-nav-padding`, the corresponding Input should be named `bottomNavPadding`