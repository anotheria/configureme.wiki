# ConfigureMe JMX MBeans
ConfigureMe exposes information about the current configurations via JMX MBeans.

## Supported MBeans
| Name | Description |
|-|-|
| WatchedConfigFiles | Provides the ability to view in current project list of all configuration files, which are watched. |
| ConfigInfo | This type of mBean created for each config and contains config file name, map of attributes, which used by default environment. Also contain method, which show config content. |

## MBean class structure
### WatchedConfigFiles
| Field name | Description |
|-|-|
| configNames | set of configuration files names |

