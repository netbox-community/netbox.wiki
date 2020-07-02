# Intro to Plugins

[Plugins](https://netbox.readthedocs.io/en/stable/plugins/#plugins) are packaged Django apps that can be installed alongside NetBox to provide custom functionality not present in the core application. Plugins can introduce their own models and views, but cannot interfere with existing components. A NetBox user may opt to install plugins provided by the community or build his or her own.

Plugins are supported on NetBox v2.8 and later.  As of v2.8, plugins are considered a beta feature.

* [Plugins Documentation](https://netbox.readthedocs.io/en/stable/plugins/#plugins)
* [netbox-animal-sounds](https://github.com/netbox-community/netbox-animal-sounds) a reference plugin for developers to learn from

# Getting Featured

If you want you plugin listed on this page, add the topic [netbox-plugin](https://github.com/topics/netbox-plugin) to your repository.  For plugins to be listed here, they should be at least in working form.  That will highlight the plugin to the NetBox maintainers, and we will get around to adding your plugin to this page.

# Plugin Support

Each plugin is not maintained by the NetBox core and are in varying states.  Please open feature requests and other issues with the plugin project directly.  If a developer needs to request a feature or bug fix for the plugins function within the core NetBox repository, they can do so as normally.

# Plugin Repositories

* [Dynamic DNS Connector for NetBox](https://github.com/sjm-steffann/netbox-ddns) - Dynamic DNS manager using NetBox
* [NetBox Onboarding Plugin](https://github.com/networktocode/ntc-netbox-plugin-onboarding) - A plugin for NetBox to easily onboard new devices.
* [NetBox PDU Plugin](https://github.com/minitriga/axians-netbox-plugin-pdu) - A plugin to add realtime PDU power polling to NetBox.
* [Netbox Plugin for SSO using SAML2](https://github.com/jeremyschulman/netbox-plugin-auth-saml2) - This repository provides a Netbox plugin that can be used to integrate with a SAML SSO system, such as Okta.
* [NetBox Plugin to order interfaces in a slightly different way](https://github.com/sjm-steffann/netbox-reorder) - This plugin changes the interface ordering algorithm
* [Netbox Topology Views Plugin](https://github.com/mattieserver/netbox-topology-views) - A netbox plugin that draws topology views
* [NetBox Virtual Circuit Plugin](https://github.com/vapor-ware/netbox-virtual-circuit-plugin) - A plugin for NetBox that supports Virtual Circuit management.
* [NextBox UI Plugin](https://github.com/iDebugAll/nextbox-ui-plugin) - A topology visualization plugin for Netbox powered by NextUI Toolkit
* [Palo Alto Networks firewall/Panorama NetBox plugin](https://github.com/rodvand/netbox-paloalto) - NetBox plugin for listing firewall rules (from a Palo Alto Networks firewall/Panorama) associated with a NetBox object.
* [vCenter integration plugin for NetBox](https://github.com/sjm-steffann/netbox-vcenter) - This plugin shows live data from vCenter clusters in NetBox, making it easier for administrators to make sure that reality reflects what is documented in NetBox.
