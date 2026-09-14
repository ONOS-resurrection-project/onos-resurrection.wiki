# Web UI - Client side framework libraries

# Overview

Most of the ONOS Web UI framework code is implemented as [Angular services](https://docs.angularjs.org/guide/services) ([factories, in fact](http://stackoverflow.com/questions/15666048/service-vs-provider-vs-factory)). This page provides a brief summary of these factories, with links to pages giving more detail.

The source code can be found in ***[web/gui/src/main/webapp/app/fw/](https://github.com/opennetworkinglab/onos/tree/master/web/gui/src/main/webapp/app/fw)***.

# Layer

The module holding these services is **`onosLayer`** defined in **`layer/layer.js`**.

| Service | Description |
| --- | --- |
| [FlashService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-flashservice) | Allows application code to flash transient messages on the screen. |
| [LoadingService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-loadingservice) | Provides the ONOS-branded "Loading..." animation. |
| [PanelService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-panelservice) | Provides an API to create and destroy "fly-in" panels. |
| [DialogService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-dialogservice) | Builds on the panel service to create a dialog panel. |
| [QuickHelpService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-quickhelpservice) | Renders the Quick Help panel. |
| [VeilService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-veilservice) | Manages an masking layer that appears when the web-socket connection fails. |

# Mast

The module holding these services is **`onosMast`** defined in **`mast/mast.js`**.

| Service | Description |
| --- | --- |
| [MastService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-mastservice) | Provides functions relating to the masthead. |

# Nav

The module holding these services is **`onosNav`** defined in **`nav/nav.js`**.

| Service | Description |
| --- | --- |
| [NavService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-navservice) | Manages the menu navigation pane. |

# Remote

The module holding these services is **`onosRemote`** defined in **`remote/remote.js`**.

| Service | Description |
| --- | --- |
| [RestService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-restservice) | Abstracts rest calls using the `$http` service. |
| [UrlFnService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-urlfnservice) | Creates URL strings for REST or web-socket calls. |
| [WebSocketService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-websocketservice) | Handles Websocket events (bind, unbind, listeners). |
| [WSock](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-wsock) | Web-socket wrapper to facilitate unit-testing with mock web-sockets. |

# SVG

The module holding these services is **`onosSvg`** defined in **`svg/svg.js`**.

| Service | Description |
| --- | --- |
| [GeoDataService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-geodataservice) | Fetches and caches TopoJSON data, providing an API for creating a path generator for that data. |
| [GlyphService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-glyphservice) | Add, load, and register SVG symbols (glyphs). |
| [IconService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-iconservice) | Add, load, and register SVG icons via a service (abstraction of GlyphService) or a directive. |
| [MapService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-mapservice) | Loads graphical maps into the SVG layer. |
| [SvgUtilService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-svgutilservice) | General SVG utility functions. |
| [ZoomService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-zoomservice) | Creates a "zoomer" to manage zoom functions in an SVG layer. |

# Util

The module holding these services is **`onosUtil`** defined in **`util/util.js`**.

| Service | Description |
| --- | --- |
| [FnService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-fnservice) | Provides general purpose functions useful throughout the application. |
| [KeyService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-keyservice) | Provides key-bindings to function callbacks. |
| [PrefsService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-prefsservice) | Persists user settings in the browser's cookies. |
| [RandomService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-randomservice) | Encapsulated randomness. |
| [ThemeService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-themeservice) | Manages UI themes (*light* and *dark*). |

# Widget

The module holding these services is **`onosWidget`** defined in **`widget/widget.js`**.

| Service | Description |
| --- | --- |
| [ButtonService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-buttonservice) | Provides an API to create buttons, toggles, and radio button sets. |
| [Table Directives](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-table-directives) | Defines Angular directives for [tabular views](onos-guides-administrator-guide-interacting-with-onos-the-onos-web-gui-gui-tabular-view). |
| [TableBuilderService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-tablebuilderservice) | Provides an API to create a generic table view client model. |
| [ToolbarService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-toolbarservice) | Provides an API to create a toolbar. |
| [TooltipService](onos-guides-developer-guide-appendix-f-web-ui-framework-libraries-web-ui-client-side-framework-libraries-ui-service-tooltipservice) | Provides an API and a directive to install tooltips. |
