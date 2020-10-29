# Intro to Plugins

[Plugins](https://netbox.readthedocs.io/en/stable/plugins/#plugins) are packaged Django apps that can be installed alongside NetBox to provide custom functionality not present in the core application. Plugins can introduce their own models and views, but cannot interfere with existing components. A NetBox user may opt to install plugins provided by the community or build his or her own.

Plugins are supported on NetBox v2.8 and later.

* [Plugins Documentation](https://netbox.readthedocs.io/en/stable/plugins/#plugins)

# Publishing Plugins

NetBox plugins published on GitHub should apply the [netbox-plugin](https://github.com/topics/netbox-plugin) topic. This will help interested users find new plugins.

# Plugin Support

Each plugin is not maintained by the NetBox core and are in varying states.  Please open feature requests and other issues with the plugin project directly.  If a developer needs to request a feature or bug fix for the plugins function within the core NetBox repository, they can do so as normally.
