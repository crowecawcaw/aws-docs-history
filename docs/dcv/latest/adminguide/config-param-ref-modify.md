

# Modifying configuration parameters

This section describes how to modify the configuration parameters for your Amazon DCV server. For more information about the registry keys for Windows servers, sections for Linux servers, parameter names, types, and valid values, see the [Amazon DCV Server parameter reference](config-param-ref.md).

**Topics**
+ [Windows Amazon DCV Servers](#config-param-ref-win)
+ [Linux Amazon DCV servers](#config-param-ref-linux)
+ [macOS Amazon DCV servers](#config-param-ref-macos)
+ [Quoting parameter values](#config-param-ref-quoting)

## Windows Amazon DCV Servers
<a name="config-param-ref-win"></a>

For Windows Amazon DCV servers, modify the configuration parameters using the Command Line Tool (see [Using the Command Line Tool to Manage Sessions](managing-sessions-cli.md)), or by editing the Windows registries with the Windows Registry Editor, PowerShell, or the command line.

**To modify a configuration parameter using the Command Line Tool**

This procedure changes the value of a configuration parameter on a Windows Amazon DCV server without opening the Windows registries.

1. Run the command line as the administrator.

1. Navigate to the folder where the `dcv.exe` file is located, `C:\Program Files\NICE\DCV\Server\bin\` by default.

1. Run the following command, replacing the placeholders with your own values.

   ```
   C:\>  dcv.exe set-config --section {{section}} --key {{parameter_name}} {{parameter_value}}
   ```  
{{section}}  
The registry key in which the parameter exists.  
{{parameter\_name}}  
The name of the parameter.  
{{parameter\_value}}  
The new value for the parameter. Quote the value according to the type of the parameter, as described in [Quoting parameter values](#config-param-ref-quoting).

   For the registry keys, parameter names, types, and valid values, see the [Amazon DCV Server parameter reference](config-param-ref.md).

   The command writes the new value to the registry key. When the new value takes effect depends on the reload context of the parameter. Some parameters take effect immediately, others require a new connection, a new session or a restart of the Amazon DCV server. For the reload context of each parameter and the action that it requires, see the [Amazon DCV Server parameter reference](config-param-ref.md).

**To modify a configuration parameter using the Windows Registry Editor**

1. Open the Windows Registry Editor.

1. Navigate to the following registry path:

   ```
   HKEY_USERS\S-1-5-18\Software\GSettings\com\nicesoftware\dcv\
   ```

1. Select the registry key in which the parameter exists. If the registry key does not exist, create it using the exact key name described in the [Amazon DCV Server parameter reference](config-param-ref.md).

1. Open (double-click) the parameter. If the parameter does not exist, add it using the type and name described in the [Amazon DCV Server parameter reference](config-param-ref.md). 

**To modify a configuration parameter using the PowerShell**

1. Run PowerShell as the administrator.

1. Add the registry key using the key name described in the [Amazon DCV Server parameter reference](config-param-ref.md).

   ```
   PS C:\>  New-Item -Path "Microsoft.PowerShell.Core\Registry::\HKEY_USERS\S-1-5-18\Software\GSettings\com\nicesoftware\dcv\" -Name {{registry_key}} -Force
   ```

1. Create the parameter in the registry key using the type and name described in the [Amazon DCV Server parameter reference](config-param-ref.md).

   ```
   PS C:\>  New-ItemProperty -Path "Microsoft.PowerShell.Core\Registry::\HKEY_USERS\S-1-5-18\Software\GSettings\com\nicesoftware\dcv\{{registry_key}}" -Name {{parameter_name}} -PropertyType {{parameter_type}} -Value {{parameter_value}} -Force
   ```

**To modify a configuration using the command line**

1. Run the command line as the administrator.

1. Create the registry key and add the parameter using the key name, and parameter type and name described in the [Amazon DCV Server parameter reference](config-param-ref.md).

   ```
   C:\>  reg.exe ADD "HKEY_USERS\S-1-5-18\Software\GSettings\com\nicesoftware\dcv\{{registry_key}}" /v {{parameter_name}} /t {{parameter_type}} /d {{parameter_value}} /f
   ```

## Linux Amazon DCV servers
<a name="config-param-ref-linux"></a>

For Linux Amazon DCV servers, the configuration parameters can be modified using the Command Line Tool (see [Using the Command Line Tool to Manage Sessions](managing-sessions-cli.md)), a text editor, or other command-line tools, such as **crudini**.

**To modify a configuration parameter using the Command Line Tool**

This procedure changes the value of a configuration parameter on a Linux Amazon DCV server without editing `/etc/dcv/dcv.conf` directly.

1. Open a terminal.

1. Run the following command, replacing the placeholders with your own values.

   ```
   $  sudo dcv set-config --section {{section}} --key {{parameter_name}} {{parameter_value}}
   ```  
{{section}}  
The section in which the parameter exists.  
{{parameter\_name}}  
The name of the parameter.  
{{parameter\_value}}  
The new value for the parameter. Quote the value according to the type of the parameter, as described in [Quoting parameter values](#config-param-ref-quoting).

   For the sections, parameter names, types, and valid values, see the [Amazon DCV Server parameter reference](config-param-ref.md).

   The command writes the new value to the registry key. When the new value takes effect depends on the reload context of the parameter. Some parameters take effect immediately, others require a new connection, a new session or a restart of the Amazon DCV server. For the reload context of each parameter and the action that it requires, see the [Amazon DCV Server parameter reference](config-param-ref.md).

**To modify a configuration parameter using a text editor**

1. Open `/etc/dcv/dcv.conf` using your preferred text editor.

1. Locate the appropriate section in the file. If the section does not exist, add it using the section name described in the [Amazon DCV Server parameter reference](config-param-ref.md).

   ```
   [{{section}}]
   ```

1. Locate the parameter in the section and modify the value. If the parameter does not exist in the section, add it using the parameter name described in the [Amazon DCV Server parameter reference](config-param-ref.md).

   ```
   {{parameter_name}}="{{parameter_value}}"
   ```

1. Save and close the file.

**To modify a configuration parameter using crudini**  
Create the section and add the parameter using the section and parameter names described in the [Amazon DCV Server parameter reference](config-param-ref.md).

```
$  sudo crudini --set /etc/dcv/dcv.conf {{section_name}} {{parameter_name}} '{{parameter_value}}'
```

## macOS Amazon DCV servers
<a name="config-param-ref-macos"></a>

For macOS Amazon DCV servers, the configuration parameters can be modified using the Command Line Tool (see [Using the Command Line Tool to Manage Sessions](managing-sessions-cli.md)), a text editor, or other command-line tools, such as **crudini**.

**To modify a configuration parameter using the Command Line Tool**

This procedure changes the value of a configuration parameter on a macOS Amazon DCV server without editing `/etc/dcv/dcv.conf` directly.

1. Open a terminal.

1. Run the following command, replacing the placeholders with your own values.

   ```
   $  sudo dcv set-config --section {{section}} --key {{parameter_name}} {{parameter_value}}
   ```  
{{section}}  
The section in which the parameter exists.  
{{parameter\_name}}  
The name of the parameter.  
{{parameter\_value}}  
The new value for the parameter. Quote the value according to the type of the parameter, as described in [Quoting parameter values](#config-param-ref-quoting).

   For the sections, parameter names, types, and valid values, see the [Amazon DCV Server parameter reference](config-param-ref.md).

   The command writes the new value to the registry key. When the new value takes effect depends on the reload context of the parameter. Some parameters take effect immediately, others require a new connection, a new session or a restart of the Amazon DCV server. For the reload context of each parameter and the action that it requires, see the [Amazon DCV Server parameter reference](config-param-ref.md).

**To modify a configuration parameter using a text editor**

1. Open `/etc/dcv/dcv.conf` using your preferred text editor.

1. Locate the appropriate section in the file. If the section does not exist, add it using the section name described in the [Amazon DCV Server parameter reference](config-param-ref.md).

   ```
   [{{section}}]
   ```

1. Locate the parameter in the section and modify the value. If the parameter does not exist in the section, add it using the parameter name described in the [Amazon DCV Server parameter reference](config-param-ref.md).

   ```
   {{parameter_name}}="{{parameter_value}}"
   ```

1. Save and close the file.

**To modify a configuration parameter using crudini**  
Create the section and add the parameter using the section and parameter names described in the [Amazon DCV Server parameter reference](config-param-ref.md).

```
$  sudo crudini --set /etc/dcv/dcv.conf {{section_name}} {{parameter_name}} '{{parameter_value}}'
```

## Quoting parameter values
<a name="config-param-ref-quoting"></a>

When you use the Command Line Tool, the `dcv set-config` command interprets the value that you pass according to the type of the parameter that you are setting. Check the **Default value** column and the parameter description in the [Amazon DCV Server parameter reference](config-param-ref.md) to see whether the parameter holds a string, a list, a number, or a boolean, then quote the value as described in the following list. The same quoting applies on Windows, Linux, and macOS Amazon DCV servers.

String values  
Enclose the value in single quotes inside double quotes. The double quotes prevent the command line from removing the single quotes, and the single quotes mark the value as a string.  

```
$  sudo dcv set-config --section log --key level "'debug'"
```

List values  
Enclose the whole list in double quotes. Inside the double quotes, write the list in square brackets, with each element in single quotes and elements separated by commas. To set an empty list, use `"[]"`.  

```
$  sudo dcv set-config --section display/linux --key gl-displays "[':0.0', ':0.1']"
```
The outer double quotes matter most when the elements themselves contain quotes or other characters that the command line would otherwise interpret. For example, the monitor layout parameters take a list of resolution and position values.  

```
$  sudo dcv set-config --section session-management --key virtual-session-default-layout "[{'w': <1920>, 'h': <1080>, 'x': <0>, 'y': <0>}]"
```

Numeric and boolean values  
Do not quote the value.  

```
$  sudo dcv set-config --section connectivity --key idle-timeout 30
$  sudo dcv set-config --section clipboard --key enabled true
```

To confirm the value that was stored, use the `dcv get-config` command. The command reports the stored value, which is not necessarily the value that the Amazon DCV server is currently using, because the new value is only picked up according to the reload context of the parameter.

```
$  sudo dcv get-config --section connectivity --key idle-timeout
```

**Note**  
If the value is quoted incorrectly, `dcv set-config` fails with a parsing error and the parameter keeps its previous value.  
A few parameters hold a comma-separated string rather than a list, and these must be set as a string value even though they contain several items. For an example, see [Configuring host-to-client URL redirection](config-url-redirection.md).