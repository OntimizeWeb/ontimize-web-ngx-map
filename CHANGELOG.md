## 18.0.0 (2026-12-23)
> [!NOTE]
> First stable release for **Angular 18**. This entry summarizes the changes since version `15.0.1`; the detail of the pre-release `18.0.0-next.0` is kept below.

> [!IMPORTANT]
> This version requires `ontimize-web-ngx` `18.0.0` or higher and contains breaking changes. Read the migration guide of the framework before updating from version 15:
> 👉 [MIGRATION_GUIDE.md](https://github.com/OntimizeWeb/ontimize-web-ngx/blob/18.x.x/MIGRATION_GUIDE.md)

### Features
* **Angular 18**: Migration to Angular 18.2, Angular Material 18.2 and TypeScript 5.5 ([#172](https://github.com/OntimizeWeb/ontimize-web-ngx-map/pull/172), [#173](https://github.com/OntimizeWeb/ontimize-web-ngx-map/pull/173), [#174](https://github.com/OntimizeWeb/ontimize-web-ngx-map/pull/174))
* **standalone**: All the map components are now standalone. `OMapModule` is still the entry point of the library: it registers the map services (`OMAP_PROVIDERS`), including the translations of the map. If you import the standalone components directly, add `OMAP_PROVIDERS` to the providers of the component or of the application.
* **theming**: The `o-map-theme` mixin works with Material 3 themes: the colors of the components come from the CSS custom properties of the theme. The mixin is kept, so `@include o-map-theme($theme);` still works.
* **layout**: The templates no longer use `@angular/flex-layout`. They use the `o-flex-*` CSS classes of `ontimize-web-ngx`.
* **accessibility**:
  * **o-map-workspace-layer**: The layer name is a button (`aria-pressed`), so the layer can be selected with the keyboard.
  * **o-navigator**: The search input has an accessible name (`aria-label`).
* **Quickstart**: The quickstart application is now part of this repository (`projects/ontimize-web-ngx-map-quickstart`), migrated to Angular 18.

### Breaking Changes
* **dependencies**: Angular 18.2, Node.js 20 or higher and `ontimize-web-ngx` 18.0.0 or higher are required.

---

## 18.0.0-next.0 (2026-05-06)
> [!NOTE]
> This version requires `ontimize-web-ngx` version `18.0.0-next.0` or higher.

### Features
* Migration to Angular 18.
* Migration to Angular Material 18 (Material 3). The `o-map-theme` mixin works with Material 3 themes ([ad0772a](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/ad0772a))
* All components are standalone and can be imported directly. `OMapModule` is kept for applications based on modules ([be03565](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/be03565))
* Templates migrated to the Angular control flow syntax (`@if` / `@for`) ([5649eba](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/5649eba))

### BREAKING CHANGES
* `@angular/flex-layout` is no longer used. The layout of the templates relies on the `o-flex-*` CSS classes of `ontimize-web-ngx` ([5649eba](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/5649eba))

### DEPENDENCY UPDATES
* **Updated**: Angular, Angular Material and Angular CDK to `^18.2.0`
* **Updated**: ontimize-web-ngx@18.0.0-next.0
* **Removed**: `@angular/flex-layout`

## 15.0.1 (2024-11-12)
### Features
  * New injection token `O_GEOCODING_SERVICE` for allowing GeocodingService extension ([cb2cb16](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/cb2cb16)) Closes [#155](https://github.com/OntimizeWeb/ontimize-web-ngx-map/issues/155)

## 15.0.0 (2024-02-21)
### DEPENDENCY UPDATES
* **Updated**: ontimize-web-ngx@15.0.0

## 15.0.0-beta.1 (2023-11-10)
### Features
* New file `ontimize-web-ngx-map-theme.scss` required for dark mode([39a31a4](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/39a31a4)) Closes [#98](https://github.com/OntimizeWeb/ontimize-web-ngx-map/issues/98)

### Bug Fixes
* Fixed navigation button styles in dark mode  ([39a31a4](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/39a31a4)) Closes [#98](https://github.com/OntimizeWeb/ontimize-web-ngx-map/issues/98)
* Resolve circular dependency in DI detected for **OMapWorkspaceBase** ([182b8ba](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/182b8ba)) Closes [#99](https://github.com/OntimizeWeb/ontimize-web-ngx-map/issues/99)


## 15.0.0-beta.0 (2023-09-29)
### Features
* Migration to Angular 15.
* Migration to Angular Material 15.

## 8.0.1 (2020-11-23)
### Bug Fixes
* **o-map-layer**: show custom icon in marker layers
## 8.0.0(2020-08-21)
### DEPENDENCY UPDATES
* **Updated**: ontimize-web-ngx@8.0.0

## 8.0.0-rc.0 (2020-05-29)
### Features
* **angular8:** adapt code to Angular 8.

### DEPENDENCY UPDATES
* **Updated**: ontimize-web-ngx@8.0.0-rc.0

## 4.0.2 (2019-12-17)
### Bug Fixes
* **o-map**: Fixing context menu bugs

## 4.0.1 (2019-10-07)
### Features
* **Controls**: added new variables to show/hide controls in navigator control ([2b2d775](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/2b2d775))
* **DrawControl**: exposing `editableLayers` of drawControl ([edf8510](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/edf8510))
* **DrawControl**: make `drawControlComponent` public ([0e2b1b3](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/0e2b1b3))
* **Default Base Layers**: configure default base layers protocol automatically ([40f73f0](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/40f73f0))
* **GeoJson layer options**: new parameter 'iconFromProperties' for setting icon url from properties([82b2461](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/82b2461))
* **o-map-layer-container**: new `o-map-layer-container` component ([205b154](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/205b154))
* **o-map**:
  * new `sidenav-mode`, `show-base-layers-menu`, `show-layers-menu` and `show-workspace-menu` inputs ([59053be](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/59053be))
  * Using expansion panels in sidenav menu ([59053be](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/59053be))
  * new `query-features-in-bounds` input ([a7c97bf](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/a7c97bf))
  * new outputs `onZoomStart`, `onZoomEnd`, `onZoom` ([0f0fa06](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/0f0fa06))
* **GeoJson layer options**: new parameter 'iconFromProperties' for setting icon url from properties ([82b2461](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/82b2461))
* **o-map-layer**:
 * new `layer-options` attributes: `iconRetinaUrl`, `iconSize`, `iconAnchor`, `popupAnchor`, `tooltipAnchor`, `shadowUrl`, `shadowRetinaUrl`, `shadowSize`, `shadowAnchor`, `className` ([ad0d3f2](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/ad0d3f2))
 * new `query-features-in-bounds` input ([a7c97bf](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/a7c97bf))
 * adding `popupOptions` to `layer-options` input ([e22b936]](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/e22b936]))

### BREAKING CHANGES
* **o-map-layer**: `layer-options` attribute `icon` has been renamed to `iconUrl`.

### Bug Fixes
* **o-layer-options**: fixing bugs on merging layer options ([97ba9d0](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/97ba9d0))
* **o-map**: fixing bug initializing map when it is inside a tab ([ab633e1](https://github.com/OntimizeWeb/ontimize-web-ngx-map/commit/ab633e1))

### DEPENDENCY UPDATES
* **Updated**: ontimize-web-ngx-library-tools@4.0.2 (This change does not affect to user)
* **Updated**: ontimize-web-ngx@4.0.7 (This change does not affect to user)

## 4.0.0 (2019-02-22)
### DEPENDENCY UPDATES
* **Updated**: ontimize-web-ngx@4.0.0 (This change does not affect to user)

## 4.0.0-rc.1 (2019-01-17)
### DEPENDENCY UPDATES
* **Updated**: ontimize-web-ngx@4.0.0-rc.1 (This change does not affect to user)

## 4.0.0-rc.0 (2018-11-19)
### DEPENDENCY UPDATES
* **Updated**: ontimize-web-ngx@4.0.0-rc.0 (This change does not affect to user)

## 3.0.0 (2018-09-14)
### DEV-DEPENDENCY UPDATES ###
* ontimize-web-ngx@3.0.1

## 3.0.0-rc.1 (2018-07-02)
### Bug Fixes
* **ontimize-web-ngx**: fixing bugs for updating to '*ontimize-web-ngx@3.0.0-rc.1*'

##3.0.0-rc.0 (2018-04-30)
### DEPENDENCY UPDATES ###
* **Removed**: dragula@^3.7.2
* **Removed**: ng2-dragula@1.3.1
* **Added**: ng2-dnd@5.0.2

### PEER-DEPENDENCY UPDATES ###
* **Updated**: core-js@2.5.3
* **Updated**: rxjs@5.5.6
* **Updated**: zone.js@0.8.20
* **Removed**: lodash@4.17.4

### Features
* **OntimizeWeb**: using '*ontimize-web-ngx@3.0.0-rc.0*' ([8ab87f6](https://github.com/OntimizeWeb/ontimize-web-ngx/commit/8ab87f6))
* **Angular and Angular Material**: updating versions ([8ab87f6](https://github.com/OntimizeWeb/ontimize-web-ngx/commit/8ab87f6))

### BREAKING CHANGES
* **devDependencies**: updating and removing unnecesary dependencies ([1aae84b](https://github.com/OntimizeWeb/ontimize-web-ngx/commit/1aae84b))
* **ng2-dnd**: Using '*ng2-dnd'* for draggable workspace layer components (change should be transparent to user) ([3e7ccc8](https://github.com/OntimizeWeb/ontimize-web-ngx/commit/3e7ccc8))

## 2.0.4 (2017-12-21)
### Bug Fixes
* **o-map-layer**: fixing initialization bug ([#29](https://github.com/OntimizeWeb/ontimize-web-ng2-map/issues/29)) ([95dd56d](https://github.com/OntimizeWeb/ontimize-web-ng2-map/commit/95dd56d))

## 2.0.3 (2017-12-20)
### Features
* **o-map-crs**: new '*o-map-crs*' component ([#24](https://github.com/OntimizeWeb/ontimize-web-ng2-map/issues/24)) ([e43a2fc](https://github.com/OntimizeWeb/ontimize-web-ng2-map/commit/e43a2fc))
  * **o-map-layer**: new '*crs*' and '*crs-configuration*' inputs.
* **o-map-draw-controls**: new '*o-map-draw-controls*' component ([#25](https://github.com/OntimizeWeb/ontimize-web-ng2-map/issues/25)) ([4f0fafe](https://github.com/OntimizeWeb/ontimize-web-ng2-map/commit/4f0fafe)) ([f084589](https://github.com/OntimizeWeb/ontimize-web-ng2-map/commit/f084589))
  * **o-map**: adding default draw controls if '*draw-controls*' input is true and no there is no inner '*o-map-draw-controls*' component.
* **o-map**: new '*onClick*', '*onDrag*', '*onMove*', '*onMoveEnd*' and '*onZoomLevelsChange*' outputs ([4f0fafe](https://github.com/OntimizeWeb/ontimize-web-ng2-map/commit/4f0fafe))
* **o-map**: new draw events outputs ([4f0fafe](https://github.com/OntimizeWeb/ontimize-web-ng2-map/commit/4f0fafe))
  * '*onDrawEvent*': triggered on each map draw control event.
  * draw:created     => '*onDrawCreated*'
  * draw:edited      => '*onDrawEdited*'
  * draw:deleted     => '*onDrawDeleted*'
  * draw:drawstart   => '*onDrawDrawStart*'
  * draw:drawstop    => '*onDrawDrawstop*'
  * draw:drawvertex  => '*onDrawvertex*'
  * draw:editstart   => '*onDrawEditStart*'
  * draw:editmove    => '*onDrawEditMove*'
  * draw:editresize  => '*onDrawEditResize*'
  * draw:editvertex  => '*onDrawEditvertex*'
  * draw:editstop    => '*onDrawEditStop*'
  * draw:deletestart => '*onDrawDeleteStart*'
  * draw:deletestop  => '*onDrawDeleteStop*'

### BREAKING CHANGES
* **o-map**: '*events*' property no longer exists. All events now are declared in the '*OMapComponent*' ([4f0fafe](https://github.com/OntimizeWeb/ontimize-web-ng2-map/commit4f0fafe/))

## 2.0.2 (2017-10-27)
### Features
* **o-map**: adding '*search-control-button-visible*' (default value = true) ([22#](https://github.com/OntimizeWeb/ontimize-web-ng2-map/issues/22)) ([10e88bc](https://github.com/OntimizeWeb/ontimize-web-ng2-map/commit/10e88bc))

### Bug Fixes
* **TranslateMapService**: fixing initial language bug ([#18](https://github.com/OntimizeWeb/ontimize-web-ng2-map/issues/18)) ([b3eca7d](https://github.com/OntimizeWeb/ontimize-web-ng2-map/commit/b3eca7d))
* **ontimize-web-ngx-map**: fixing bugs in '*ontimize-web-ngx-map/styles.scss*' and '*ontimize-web-ngx-map/assets*' ([#21](https://github.com/OntimizeWeb/ontimize-web-ng2-map/issues/21)) ([643831b](https://github.com/OntimizeWeb/ontimize-web-ng2-map/commit/643831b))
* **o-map-workspace**: dragging bugs fixed ([20#](https://github.com/OntimizeWeb/ontimize-web-ng2-map/issues/20)) ([f545586](https://github.com/OntimizeWeb/ontimize-web-ng2-map/commit/f545586))

## 2.0.1 (2017-10-20)
### Features
* **ontimize-web-ngx-map**: leafleat styles and some neccesary assets are now included in '*ontimize-web-ngx-map/styles.scss*' and '*ontimize-web-ngx-map/assets*' ([#14](https://github.com/OntimizeWeb/ontimize-web-ng2-map/issues/14)) ([a200c74](https://github.com/OntimizeWeb/ontimize-web-ng2-map/commit/a200c74)).

## 2.0.0 (2017-09-27)
### DEV-DEPENDENCY UPDATES ###
* **Updated**: ontimize-web-ngx@2.0.0
* **Updated**: @angular/cli@1.3.2
* **Updated**: @ngx-translate/core@8.0.0
* **Updated**: @angular@4.3.6
* **Updated**: @angular/material@2.0.0-beta.10
* **Updated**: @angular/cdk@2.0.0-beta.10
* **Updated**: @angular/flex-layout@2.0.0-beta.9

### BREAKING CHANGES
* **OMapModule**: '*ontimize-web-ng2-map*' is now called '*ontimize-web-ngx-map*'.

**IMPORTANT: you must update your imports for changing '*ontimize-web-ng2-map*' for '*ontimize-web-ngx-map*'. This includes module and components import and '*styles.scss*' reference.

## 2.0.0-rc.2 (2017-09-20)
### Features
* **ontimize-web-ng2-map**: '*OMapModule*' is now AoT compatible.

### DEPENDENCY UPDATES ###
* **Added**: leaflet.heat@0.2.0

### Bug Fixes
* **o-map**: fixing errors when '*o-map*' is inside a tab ([#12](https://github.com/OntimizeWeb/ontimize-web-ng2-map/issues/12)) ([4ae8fbd](https://github.com/OntimizeWeb/ontimize-web-ng2-map/commit/4ae8fbd))
* **o-navigator-item**: fixing search results alignment bug ([#13](https://github.com/OntimizeWeb/ontimize-web-ng2-map/issues/13)) ([370c0ab](https://github.com/OntimizeWeb/ontimize-web-ng2-map/commit/370c0ab))
* **o-map**: fixing styles bugs ([#13](https://github.com/OntimizeWeb/ontimize-web-ng2-map/issues/13)) ([72c6f82](https://github.com/OntimizeWeb/ontimize-web-ng2-map/commit/72c6f82))
* **o-map-layer-group**: fixing display problems ([#10](https://github.com/OntimizeWeb/ontimize-web-ng2-map/issues/10)) ([52a3cec](https://github.com/OntimizeWeb/ontimize-web-ng2-map/commit/52a3cec))

## 1.0.2 (2017-06-20)
### Features
* **o-map**: adding '*onToggleWSLayerSelected*', '*onToggleWSLayerVisibility*' and '*onToggleWSLayerInWS*' outputs.
* **o-map-workspace**: adding '*onToggleWSLayerSelected*', '*onToggleWSLayerVisibility*' and '*onToggleWSLayerInWS*' outputs.
* **o-map-workspace-layer**: adding '*onToggleSelected*', '*onToggleVisibility*' and '*onToggleInWS*' outputs.

## 1.0.1 (2017-04-18)
### PEER-DEPENDENCY UPDATES ###
* **Updated**: ontimize-web-ng2@1.2.3
* **Updated**: @angular@2.4.2
* **Updated**: @angular/router@3.4.2
* **Updated**: @angular/material@2.0.0-beta.1
* **Updated**: rxjs@5.0.1
* **Updated**: zone.js@0.7.4
* **Updated**: moment@2.17.1
* **Updated**: ng2-translate@5.0.0

## 1.0.0 (2017-01-24)
### Features
* **angular2:** version 2.1.2.
* **angular2 router:** version 3.0.0-rc.2.
* **angular2 material:** version v2.0.0-alpha.10.

## 1.0.0-rc.0 (2016-10-13)
### Features
* **build:** first release candidate
